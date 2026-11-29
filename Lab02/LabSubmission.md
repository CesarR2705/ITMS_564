# ITMS 564 Lab02: Identity Management as Code with Terraform

## Fixes I Made

1. **`terraform/modules/secure_bucket/main.tf`.** `var.extra_policy_json == "" ? [] : jsondecode(...).Statement` fails `terraform plan` with *Inconsistent conditional result types*, because an empty tuple and a 3 element tuple are different types. I decode in both branches instead: `jsondecode(var.extra_policy_json == "" ? "{\"Statement\":[]}" : var.extra_policy_json).Statement`.
2. **`terraform/storage.tf`.** The data and artifact buckets passed `log_bucket = module.log_bucket.id`, which is unknown at plan time, so the module's `count` failed with *Invalid count argument*. I pass the known name `local.log_bucket` instead and added `depends_on = [module.log_bucket]` so the log bucket is still created first.
3. **Three policy files** still had spaces from the PDF line wrapping (`iam:EnableMFADe vice`, `s ts:GetSessionToken`, `iam:SimulateP rincipalPolicy`, `iam:Atta chUserPolicy`, `iam:Put RolePolicy`, `$ {account_id}` and others). IAM refused them with *MalformedPolicyDocument*. I removed the spaces and applied again.

## What Didn't Match the Manual

- **Lockout:** six 200s, not five 200s and a 429. The lock only kicked in on the 11th attempt, because the counter is per gunicorn worker and there are two workers.
- **App events:** `login_failed`, `mfa_failed` and `login_locked_out` never reach CloudWatch. `log_event` prints to stdout (the systemd journal), but the CloudWatch agent only ships `access.log` and `error.log`. I found them in the journal on the web server instead.
- **Risky IAM alert:** no email arrived. The `CreateAccessKey` event is in CloudTrail (us-east-1), but the EventBridge rule matched nothing because the trail is single region in us-east-2 (`is_multi_region_trail = false`). `investigate.sh` misses it too, since it only searches us-east-2.
- **MFA enrollment:** my first try failed. I took about 6 minutes on the MFA page, but Cognito's sign-in session lasts 3, so every code was refused and I got locked out. Starting over and finishing within 3 minutes worked.

## Part B: Remote Terraform State

**Q1. State is a secret. Name three secrets that end up in the Terraform state file of this lab and explain why Terraform has to store them. List the protections the state bucket has, and say what the S3 lock object (use_lockfile) prevents.**

Three of them are the Cognito admin password (`random_password.admin`), the internal service token (`random_password.token_current` and `token_previous`), and the internal CA's private key (`tls_private_key.ca`). The Flask cookie key and the four service private keys are in there too. Terraform generates them with the `random` and `tls` providers, so the state is the only place they exist. It needs them on every later run to pass them to other resources (Parameter Store, the certificates it signs) and to compare what it built with what it wants. Otherwise it would make new values every time.

The state bucket (`bootstrap/main.tf`) is:

- **Private:** all four Block Public Access settings on, and BucketOwnerEnforced, so no ACLs.
- **Encrypted:** SSE-S3 (AES256) with a bucket key.
- **Versioned,** so an older state can be recovered.
- **TLS only:** the bucket policy denies any request with `aws:SecureTransport = false`.
- **Cleaned up:** a lifecycle rule removes old versions after 30 days.

The backend also sets `encrypt = true`, and `.gitignore` keeps `*.tfstate`, `tfplan` and `terraform.tfvars` out of git.

`use_lockfile = true` makes Terraform write a lock object (`lab02/terraform.tfstate.tflock`) next to the state before it changes anything. A second `terraform apply` at the same time sees the lock and stops, so two runs can't overwrite each other's state or build the same thing twice.

## Part C: The Two Tier Network

**Q2. What makes a subnet private? Point to the lines in network.tf that make public_a public and private_a private. What would happen to the private services if someone added a route to the internet gateway to the private route table? Why does the lab use a NAT instance, and what are the cost and security trade offs against a NAT gateway and against interface endpoints?**

A subnet is private because its route table has no route to the internet gateway. In `locals.tf`, line 15 gives `public_a` `public = true` and line 17 gives `private_a` `public = false`. In `network.tf`:

- **Lines 39 to 43** (`aws_route.public_internet`) send `0.0.0.0/0` from the public route table to the internet gateway.
- **Lines 51 to 55** (`aws_route.private_via_nat`) send `0.0.0.0/0` from the private route table to the NAT instance's network interface.
- **Lines 57 to 61** attach each subnet to the public or private table based on its `public` flag.
- **Line 29** (`map_public_ip_on_launch = false`) means no instance gets a public IP unless it asks for one.

A route table can only hold one `0.0.0.0/0` route, so pointing the private one at the internet gateway would cut the private servers off from the NAT. They have no public IP, so the gateway can't translate their traffic. Their calls to IAM, SSM and Cognito would fail, and onboarding, offboarding and the dashboard would stop working. It would also quietly make the subnet public: if anyone later gave one of those servers a public or Elastic IP, it would be reachable from the internet with only the security group and NACL in the way.

The lab needs a way out because IAM has no VPC endpoint, and it uses a NAT instance because a t3.micro is free tier.

- **NAT gateway:** about $0.045 an hour (about $32 a month) plus a charge per GB. It's managed, highly available inside its AZ and patched by AWS. My NAT instance is a single point of failure I have to maintain, but I control exactly what it forwards (iptables `FORWARD` policy DROP, only TCP 443 from the VPC).
- **Interface endpoints:** keep traffic to SSM, STS and CloudWatch Logs on the AWS network with no NAT, but cost about $0.01 an hour per endpoint per AZ plus data. Several of them would cost more than the lab's budget, and IAM still wouldn't be covered.

**Q3. Two firewalls. Rule 105 in the public network ACL denies port 8443 after rule 100 allows your address, and rule 120 allows ephemeral ports. Explain why the deny is still needed, why the ACL needs reply rules and the security group does not, and give one thing each firewall can do that the other cannot.**

Rule 120 allows TCP 1024 to 65535 from anywhere so replies can come back, and 8443 is inside that range. Without rule 105, anyone on the internet would match rule 120 on port 8443, and the web security group would be the only thing protecting the console. NACL rules are checked lowest number first and the first match wins, so rule 100 lets my /32 in, rule 105 drops everyone else on 8443, and only then does rule 120 open the ephemeral range.

A NACL is stateless. It looks at each packet on its own and doesn't know it's a reply, so it needs return rules in both directions (inbound and outbound rule 120). A security group is stateful: if it allowed the request, it allows the reply.

- **Only a NACL** can explicitly deny traffic and protect the whole subnet, including an instance launched with the wrong security group. A security group can only allow.
- **Only a security group** can use another security group as the source ("only the web SG may call port 5003"), which follows the instances even if their IPs change. A NACL can only match CIDR blocks.

I checked both in H1: ports 22, 5001 and 8080 timed out from my container, and the flow log recorded those probes as REJECT.

## Part D: Identity as Code

**Q4. One server, one role. Each microservice now has its own server and its own IAM role. What risk does this remove compared with several services sharing one role? Open svc-onboarding.json.tftpl and name the condition that stops the onboarding service from attaching AdministratorAccess, and one way a service that can create users might still escalate if the policy were careless.**

With one shared role, a bug in any service (say, remote code execution in the read-only dashboard) gives the attacker every service's permissions: create users, attach policies, read all the data. With one role per server, a hacked dashboard can only read, and a hacked offboarding service can only switch users off. That limits the blast radius, and CloudTrail shows exactly which service did what.

In `svc-onboarding.json.tftpl`, the statement `AttachOnlyTheMFAGuardPolicy` allows `iam:AttachUserPolicy` only with `"ArnEquals": {"iam:PolicyARN": "arn:aws:iam::<account>:policy/nimbus/Nimbus-RequireMFA"}`. Any other ARN, including `arn:aws:iam::aws:policy/AdministratorAccess`, matches no allow and is implicitly denied. The policy simulator proved it:

| Test | Result |
|---|---|
| Attach AdministratorAccess | `implicitDeny` |
| Attach Nimbus-RequireMFA | `allowed` |
| `iam:CreateLoginProfile` on my own lab user | `implicitDeny`, because resources are limited to `user/nimbus/*` |

A careless policy could still let a service that creates users escalate:

- **`iam:AddUserToGroup` on `"*"`:** create a user and add it to an admin group.
- **`iam:CreateLoginProfile` or `iam:CreateAccessKey` on all users:** set a password or make keys for an existing admin.
- **`iam:PutUserPolicy`:** give its new user an inline admin policy.

Even here, the group resource is `group/nimbus/*`, so if someone later creates a powerful group under `/nimbus/`, onboarding could add users to it.

## Part E: Secrets and Mutual TLS

**Q5. Layers between services. A request to a private service must pass the network rules, mutual TLS, the internal token and the admin JWT. For each of the four, name one attack it stops and one it does not. Why do the certificates in this lab live only 72 hours?**

| Layer | Stops | Doesn't stop |
|---|---|---|
| **Network rules** (security groups with the web SG as the only source, plus the private NACL) | Anyone on the internet or any other machine in the VPC connecting to ports 5001 to 5003 | An attacker who already took over the web server, since that traffic comes from the allowed source |
| **Mutual TLS** | A caller without a certificate signed by our private CA (H2: no cert failed in the handshake, `000`, curl exit 56), and anyone pretending to be the server | Someone who steals a service's private key from its server or Parameter Store, or who controls the web server and uses its certificate |
| **Internal token** (compared in constant time) | A caller with a valid certificate who doesn't know the shared secret (H2: cert but no token gave `401`) | Anyone who can read `/nimbus/internal-token/current` (the web role can), or a token that leaked into a log |
| **Admin JWT** | Requests that don't come from a real, MFA-signed-in admin, even from the web server with the right cert and token (H2: cert and token but no JWT gave `401`) | A stolen access token replayed until it expires, or a real admin who is malicious |

The certificates live only 72 hours (`validity_period_hours = 72` in `pki.tf`) because the lab has no revocation list, so expiry is the only way a stolen key stops working. A short life limits how long a leaked key is useful, and the lab only runs for a few hours anyway.

**Q6 (explore). Where should secrets live? Compare SSM Parameter Store SecureString, AWS Secrets Manager and HashiCorp Vault for rotation, cost, auditing and access control. Then explain why secrets generated by Terraform are still exposed through the state file, and two ways to avoid that.**

| | Parameter Store SecureString | AWS Secrets Manager | HashiCorp Vault |
|---|---|---|---|
| Rotation | None built in. We do it ourselves (`rotate_token.sh` with a current and a previous parameter) | Built-in scheduled rotation with a Lambda function, ready-made for RDS and other databases [1] | Dynamic secrets: short-lived credentials created on request and revoked when the lease ends [3] |
| Cost | Standard tier free (advanced $0.05 per parameter per month) [2] | $0.40 per secret per month plus $0.05 per 10,000 API calls [1] | Open source is free but you run and secure the servers. HCP Vault is paid by the hour |
| Auditing | Every API call in CloudTrail | Every API call in CloudTrail | Its own audit devices log every request and response (sensitive values hashed) |
| Access control | IAM policies by parameter path, KMS key policy | IAM plus a resource policy on each secret, KMS | Vault policies by path, many auth methods (AWS IAM, Kubernetes, OIDC), works across clouds |

Parameter Store is right for this lab because it's free and the token rotation is simple. Secrets Manager is better when you need automatic rotation, and Vault when you want short-lived dynamic credentials or several clouds.

Wherever the secret ends up, if Terraform creates it (`random_password`, `tls_private_key`) or sets its value, the value is written in clear text into the state file. Encrypting it in Parameter Store does nothing for that copy, and anyone who can read the state bucket can read every secret. Two ways to avoid this:

1. **Let something other than Terraform create the value.** Terraform creates an empty secret, and Secrets Manager rotation or a script run after apply (like `rotate_token.sh`) sets the real value. Terraform keeps `ignore_changes` and only ever knows the name.
2. **Use ephemeral resources and write-only arguments** (Terraform 1.10 and 1.11 or newer), which pass a value to the provider without saving it in state or plan files [4].

A third option is to have the service generate the secret itself, like RDS `manage_master_user_password`.

## Part F: Cognito and JWT

**Q7. Anatomy of a JWT. Using the token you decoded in H3, name the three parts of a JWT, say which of them is encrypted, and list the checks verify_jwt makes. For two of those checks, describe the attack or mistake it prevents.**

A JWT has three base64url parts separated by dots: the header, the payload and the signature. **None of them is encrypted.** The header and payload are only encoded, so anyone holding the token can read them, and the signature only proves they haven't been changed. My H3 token:

- **Header:** `{"kid": "BoJn5OOx…", "alg": "RS256"}` (the key ID and the algorithm).
- **Payload:** `iss` (my user pool's URL), `client_id`, `token_use: access`, `username: admin`, `cognito:groups: ["admins"]`, `scope`, `auth_time`, `iat` and `exp` (30 minutes after `iat`).
- **Signature:** 342 characters.

`verify_jwt` in `cognito_auth.py` checks that:

1. Cognito is configured (it fails closed otherwise) and the token has three parts.
2. The signing key comes from the pool's JWKS and matches the `kid`.
3. The algorithm is in the fixed list `["RS256"]`.
4. The signature is valid.
5. The issuer is our pool.
6. `exp`, `iat`, `iss` and `sub` are present, and the token hasn't expired.
7. `token_use` is `access`.
8. `client_id` is our app client.
9. `cognito:groups` contains `admins`.

What some of them prevent:

- **Fixed algorithm list:** stops the `alg: none` trick (remove the signature and set the header to "none") and the HS256 trick (sign with the public key as an HMAC secret). My `alg:none` token was refused with `InvalidAlgorithmError`.
- **Signature check:** stops someone editing the payload. Changing `username` to `mallory` and keeping the original signature was refused with `InvalidSignatureError`.
- **token_use check:** prevents accepting an ID token (meant for the app to read the user's profile) as an access token.
- **client_id and issuer checks:** stop a valid token from another pool or app from being accepted here.

**Q8 (explore). The limits of a bearer token. A JWT stays valid until it expires, even if the admin has left. Explain the revocation problem and how the 30 minute lifetime reduces it. Compare the USER_PASSWORD_AUTH flow used here with the OAuth 2.0 authorization code flow with PKCE and the Cognito hosted UI, and say which you would use in production and why.**

Our services check the JWT themselves with Cognito's public keys and never ask Cognito if it's still valid. That's fast and works even if Cognito is slow, but a token stays valid until `exp` even if the admin is removed, disabled or signs out. Cognito's token revocation (`enable_token_revocation = true`) and global sign-out stop refresh tokens and make Cognito's own APIs refuse the access token, but a service that only checks the signature still accepts it [5]. Anyone who steals it, from a log or a compromised browser, can use it until it expires.

The 30 minute lifetime (`access_token_validity = 30`) caps that window. The refresh flow isn't enabled, and the console session also ends after 30 minutes. Real revocation would need a deny list of `jti` values or a call back to the identity provider.

- **`USER_PASSWORD_AUTH` (this lab):** my web server receives the admin's password and forwards it to Cognito, so a compromised web server could collect passwords. The app also has to build its own MFA pages and lockout.
- **Authorization code flow with PKCE and the hosted UI:** the browser is redirected to Cognito's own sign-in page, so the app never sees the password and gets back a one-time code. PKCE (a secret code verifier hashed into the first request) makes sure only the app that started the sign-in can swap that code for tokens [6]. The hosted UI also handles MFA, password resets and advanced security, and makes it easy to add SSO through SAML or OIDC later.

In production I'd use the code flow with PKCE and the hosted UI (or my company's identity provider through it), because the password and MFA codes never pass through my server and it's current OAuth best practice. `USER_PASSWORD_AUTH` is only reasonable for a lab or scripts, which is how `seed_employees.py` and H3 used it.

## Part G: Plan, Apply and Drift

**Q9. Plan, drift and immutable servers. Report how many resources terraform apply created (terraform state list) and what +, ~ and -/+ mean in a plan. Explain why changing one line of application code replaces the servers instead of updating them. After your hand edit in G7, how did Terraform find the change, and why would a rule that someone ADDS by hand not show in this plan?**

The plan said `Plan: 163 to add, 0 to change, 0 to destroy`. My first apply created 156 and then stopped on the three broken policy files. After I fixed them, the second apply added the last 7 (the three team policies, their three group attachments and the cleanup step). `terraform state list` then showed 169 entries: 163 managed resources and 6 data sources. The biggest groups were 14 network ACL rules, 14 security group rules, 12 SSM parameters, 9 role policies, 6 roles, 5 instances and 5 private keys.

| Symbol | Meaning |
|---|---|
| `+` | Create |
| `~` | Change in place, without replacing the resource |
| `-/+` | Destroy and create again, because an attribute that can't change in place has changed |
| `-` | Destroy |

Changing one line of app code replaces the servers because `artifact.tf` zips `app/` and names the S3 object after the zip's SHA-256. That hash goes into every server's user data, and the module sets `user_data_replace_on_change = true`. New hash, new user data, so `-/+` for the servers: fresh servers boot and install the new, hash-checked code instead of someone patching a running one (immutable infrastructure).

In G7 I changed the console rule to `0.0.0.0/0` with the AWS CLI. On `terraform plan`, Terraform refreshed every resource in its state by reading it from AWS by its stored ID (the rule `sgr-…`), compared it with the config, and showed `~ cidr_ipv4 = "0.0.0.0/0" -> "<my-ip>/32"` (`Plan: 0 to add, 1 to change, 0 to destroy`). `terraform apply` put it back, and CloudTrail showed both my `ModifySecurityGroupRules` calls.

A rule someone adds by hand wouldn't show up, because Terraform only reads objects in its state. Each rule here is a separate `aws_vpc_security_group_ingress_rule` with its own ID, so a new rule with a new ID isn't in the state and Terraform doesn't know it exists. To catch additions you need something that looks at the whole account (AWS Config, Security Hub, or a scheduled `aws ec2 describe-security-group-rules` check), or the security group's own inline rule list, which Terraform manages as a whole.

## Part H: Security Experiments

**Q10 (explore). Prove it, then reflect. Record what you saw in H2: the three requests to the dashboard service (no client certificate, certificate but no token, certificate and token but no JWT) and which layer produced each result, and the IAM, S3 and metadata results from the web server. Then explain what IMDSv2 with a hop limit of 1 protects against, and what Session Manager records that SSH does not.**

I ran the H2 commands as root on the web server through Systems Manager. The interactive `start-session` from my container closed early, so I ran the same script with SSM Run Command, which uses the same agent and instance role.

| Request from the web server | Result | Layer that produced it |
|---|---|---|
| Dashboard, no client certificate | `000` (curl exit 56, connection reset during the handshake) | Mutual TLS: gunicorn `--cert-reqs 2` refused the handshake |
| Dashboard, certificate but no token | `401` | Internal token check in `require_internal_token` |
| Dashboard, certificate and token but no JWT | `401` | Admin JWT check in the same decorator |
| `aws iam list-users` | `AccessDenied ... no identity-based policy allows the iam:ListUsers action` | The web role has no IAM permissions |
| `aws s3 ls` | `AccessDenied ... no VPC endpoint policy allows the s3:ListAllMyBuckets action` | The S3 gateway endpoint policy (it only allows our buckets) |
| Metadata without a token | `401` (with an IMDSv2 token: `200`) | IMDSv2 required |

Each request got one layer further than the one before it, which shows the layers are independent. From outside (H1), HTTPS returned 200, plain HTTP failed (curl exit 52), all six security headers were there, ports 22, 5001 and 8080 timed out, and only the web and NAT servers had public IPs. The flow log recorded my probes as REJECT, and also showed random internet scanners trying port 22 on both public IPs within minutes of the servers starting.

IMDSv2 with a hop limit of 1 protects the instance role's credentials from server-side request forgery (SSRF), where a bug tricks the app into fetching `http://169.254.169.254/latest/meta-data/iam/security-credentials/` and returning the answer. With IMDSv2 the caller first has to send a PUT to get a session token, then send that token in a header, which a simple GET-based SSRF can't do. The hop limit of 1 means the token reply can't pass through one more network hop, so a container or forwarding proxy on the instance can't get a token either [7]. This is the attack behind the 2019 Capital One breach.

Session Manager connects through the SSM agent's outbound HTTPS connection, so there's no port 22, no key pair and no bastion host. Every session start, its IAM user and the target are recorded in CloudTrail (`StartSession`), access is controlled by IAM, and Session Manager can stream every typed command and its output to S3 or CloudWatch Logs [8]. SSH only leaves an `sshd` line in the server's own log, with a shared key that doesn't say which person used it, and nothing central records what was typed. In this lab transcript logging isn't turned on, so we get CloudTrail and session history but not the full transcript. That's the next thing I'd turn on in production.

## Part I: Rotation and Incident Drill

- **I1 rotation:** both token parameters went from version 1 to version 2 at 22:14:52 UTC. The dashboard kept returning 200, and there were no `internal_auth_rejected` events.
- **I2 drill:** I offboarded james in the console (Deny-All attached, groups and password removed, status `offboarded`), then created an access key for him as the "attacker". CloudTrail (us-east-1) recorded `CreateAccessKey` on james by my lab user about 90 seconds later. The S3 audit trail had the onboard and offboard records, and I deleted the key.

| NIST phase | What happened |
|---|---|
| Detection and analysis | CloudTrail, `investigate.sh`, flow log |
| Containment | Deny-All was already attached, so the key couldn't do anything |
| Eradication | Deleted the key |
| Recovery | james stays closed, and the dashboard shows him as offboarded |
| Post incident | This write-up, including the missed alert |

- **Missed alert:** no email arrived. EventBridge in us-east-1 matched zero events because the only trail is single region in us-east-2. Setting `is_multi_region_trail = true` in `detection.tf` (still free as the first trail) should fix it, and `investigate.sh` should also search us-east-1.

## Part J: Clean Up

`terraform destroy` removed all 163 resources (the cleanup step deleted the 10 app IAM users first), the bootstrap destroy removed the state bucket (7 resources), and `grant-lab02.sh remove` detached the extra permissions. The `/nimbus/` user check and the running instance check came back empty.

Right after the destroy, the tag search (`resourcegroupstaggingapi get-resources`) still listed some lab02 ARNs, because that index lags behind. I checked each one directly: the instances were `terminated`, and the volumes, VPC, endpoint, security groups, flow log, Cognito pool, SNS topic and EventBridge rules no longer existed.

## References

1. AWS. "AWS Secrets Manager pricing." https://aws.amazon.com/secrets-manager/pricing/ and "Rotate AWS Secrets Manager secrets." https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotating-secrets.html
2. AWS. "Managing parameter tiers." https://docs.aws.amazon.com/systems-manager/latest/userguide/parameter-store-advanced-parameters.html
3. HashiCorp. "Secrets engines." https://developer.hashicorp.com/vault/docs/secrets and "Audit devices." https://developer.hashicorp.com/vault/docs/audit
4. HashiCorp. "Ephemeral values in resources." https://developer.hashicorp.com/terraform/language/manage-sensitive-data/ephemeral and "Sensitive data in state." https://developer.hashicorp.com/terraform/language/state/sensitive-data
5. AWS. "Revoking tokens." https://docs.aws.amazon.com/cognito/latest/developerguide/token-revocation.html and "Verifying a JSON Web Token." https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-verifying-a-jwt.html
6. IETF. *RFC 7636: Proof Key for Code Exchange by OAuth Public Clients*. 2015. https://www.rfc-editor.org/rfc/rfc7636 and AWS. "Authorize endpoint." https://docs.aws.amazon.com/cognito/latest/developerguide/authorization-endpoint.html
7. AWS. "Configure the Instance Metadata Service options." https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html
8. AWS. "Logging session activity." https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-logging.html
