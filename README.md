# Okta SSO and Lifecycle Management Lab

**Three apps. One login. Zero accounts created by hand.**

This is Week 4 of my 12 week IAM Engineer portfolio. I connected three applications to Okta using the three protocols that show up in almost every IAM job description (SAML, OIDC, and SCIM). Then I built a rule that puts people into the right group automatically based on their department.

Every claim in this write up is backed by a screenshot or a raw evidence file in this repo.

---

## The 30 second version

| Question | Answer |
|---|---|
| **What problem does this solve?** | People juggle a different password for every app, new hires wait for accounts, and access gets forgotten when someone changes teams. |
| **What did I build?** | One Okta tenant with a SAML app, an OIDC app, and a SCIM provisioned app, plus a group rule that assigns Sales users automatically. |
| **How did I prove it works?** | I captured the signed SAML response Okta sent, decoded the OIDC tokens, pulled the provisioned user back out of a SCIM server with an API call, and showed rule managed group membership. |
| **Tools** | Okta Integrator tenant, Template SAML 1.1 app, OIDC web app, SCIM 2.0 Test App (Header Auth), httpbin.org, OpenID Connect Debugger, ngrok, curl |
| **Built on** | September 16, 2026 |

---

## Explain it like I am in 5th grade

Picture a big school with lots of classrooms. Each classroom has its own lock and its own key. Students would carry fifty keys and teachers would spend all day making new ones.

Okta is the front office. You show your ID once, and the front office hands you a signed hall pass that every classroom trusts. That is **Single Sign On**.

Here is how the three protocols fit that picture:

| Protocol | School version | Real version |
|---|---|---|
| **SAML** | The front office writes a signed hall pass. The classroom checks the signature and lets you in. | Okta sends the app a signed XML document that says who you are. |
| **OIDC** | You get a name badge (who you are) and a ticket (what you may do). | Okta issues an ID token and an access token, both signed JWTs. |
| **SCIM** | When a new student enrolls, the front office phones every classroom and says "add this kid to your list." | Okta calls the app's API and creates, updates, or removes the account. |

And **Lifecycle Management** is the rule that says: "Anyone who joins the Sales team automatically gets the Sales team's stuff." Nobody has to remember to do it.

### Words you will see

| Word | Simple meaning |
|---|---|
| Tenant | My own private copy of Okta. |
| Identity provider (IdP) | The one who proves who you are. Here, Okta. |
| Service provider (SP) or app | The thing you want to get into. |
| Assertion | The signed statement "this is dknorrington and I vouch for them." |
| JWT | A token made of three parts, readable by anyone, but tamper proof because of the signature. |
| Claim | One fact inside a token, like an email or an expiry time. |
| Provisioning | Creating and updating accounts in an app automatically. |
| Group rule | An if/then statement that puts users into a group. |

---

## The big picture

```
                         ┌───────────────────────────┐
                         │   Okta tenant (the IdP)   │
                         │   integrator 1361404      │
                         └─────────────┬─────────────┘
                                       │
         ┌─────────────────────────────┼─────────────────────────────┐
         │                             │                             │
         ▼                             ▼                             ▼
  Lab SAML Live Test             Lab OIDC App                 Lab SCIM App
  signed SAML response           ID token + access token      user created through
  posted to httpbin.org          checked in OIDC Debugger     a SCIM 2.0 API
  (Part 1)                       (Part 2)                     (Part 3)

  Group rule: user.department equals "Sales"  →  Sales Team Auto   (Part 4)
```

---

## Part 1: SAML single sign on

### Situation
Lots of older enterprise apps only understand SAML. I needed to see with my own eyes what Okta actually sends to an app, not just click "Test" and trust a green checkmark.

### Build
1. Created a SAML app in Okta called **Lab SAML Live Test** from the Template SAML 1.1 app.
2. Pointed the **Post Back URL** and **Recipient** at `https://httpbin.org/post`. httpbin is a public site that echoes back whatever it receives, so it plays the role of the app and shows me the raw data.
3. Set **Name ID Format** to `EmailAddress` and turned on signing for both the **Response** and the **Assertion**.
4. Assigned myself to the app and launched it from Okta.

### Snag: the form would not save

I expected this template to work out of the box, the way the SCIM test app did. It did not. I filled in a label, clicked Done, and Okta refused.

![SAML template required fields error](screenshots/01_saml_template_required_fields_error.png)
*Screenshot 01, Beginning: "Please review the form to correct the following error(s)." Recipient and Post Back URL cannot be left blank.*

The error made sense once I thought about what a SAML app has to do. Okta builds a signed assertion, and then it has to **deliver** it somewhere. Those two fields are that destination:

| Field | What it does |
|---|---|
| **Post Back URL** | Where Okta sends the SAML response. |
| **Recipient** | The address written inside the assertion saying who it is meant for. The receiving app checks this to make sure the assertion was not meant for some other app. |

I did not have a real company application to receive the assertion, and I did not want to invent a fake one. **Fix:** point both fields at `https://httpbin.org/post`, a public testing service that accepts any POST request and shows exactly what it received. That turned a blocker into a benefit, because I could now see the raw assertion arrive.

![SAML app configuration](screenshots/02_saml_app_configuration_screen.png)
*Screenshot 02, after the fix: the finished SAML app with the Post Back URL and Recipient filled in, Name ID format set to EmailAddress, and the response and assertion both signed.*

### What happened
Okta sent my browser to httpbin with a form post. httpbin printed everything it received, including a long base64 value called `SAMLResponse` (8,255 bytes) and a `Target` field.

![SAML response received by httpbin](screenshots/03_saml_test_login_success.png)
*Screenshot 03, Middle: httpbin echoing the SAMLResponse that Okta posted. The Origin and Referer headers show it came from my Okta tenant.*

### Decoding the response
I base64 decoded the value into readable XML (full file in [`evidence/01_saml_response_decoded.xml`](evidence/01_saml_response_decoded.xml)) and read it field by field.

| Field | Value | What it means |
|---|---|---|
| Status | `Success` | Okta approved the login. |
| Recipient | `https://httpbin.org/post` | The only place this response is meant to go. |
| NameIdentifier | `dknorrington@zohomail.com` (emailAddress format) | Who the login is for. |
| AuthenticationMethod | `password` | How I proved it was me. |
| SubjectConfirmation | `bearer` | Anyone holding this can use it, so it has to be short lived and sent over HTTPS. |
| NotBefore / NotOnOrAfter | `02:55:02Z` to `03:05:02Z` | The assertion is only good for a 10 minute window. |
| Signature | Response and Assertion both signed with `rsa-sha1` | Proves Okta wrote it and nobody edited it. |

A trimmed view of the important part:

```xml
<saml1p:Response Recipient="https://httpbin.org/post" MajorVersion="1" MinorVersion="1">
  <saml1p:Status>
    <saml1p:StatusCode Value="samlp:Success" />
  </saml1p:Status>
  <saml1:Assertion Issuer="exk17ofhik9dZcp11698">
    <saml1:Conditions NotBefore="2026-09-17T02:55:02.110Z"
                      NotOnOrAfter="2026-09-17T03:05:02.110Z" />
    <saml1:AuthenticationStatement AuthenticationMethod="urn:oasis:names:tc:SAML:1.0:am:password">
      <saml1:NameIdentifier Format="urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress">
        dknorrington@zohomail.com
      </saml1:NameIdentifier>
    </saml1:AuthenticationStatement>
    <!-- signature trimmed -->
  </saml1:Assertion>
</saml1p:Response>
```

### Engineer notes
* **This template is SAML 1.1, not 2.0.** The tell is the `saml1p` and `saml1` prefixes and `MajorVersion="1"`. SAML 2.0 responses use `saml2p` and `saml2`. In a real project I would pick SAML 2.0 whenever the app supports it.
* **The signatures use SHA 1.** That is considered weak today. Okta's SAML 2.0 apps default to SHA 256, which is what I would use in production.
* **The 10 minute window is on purpose.** Short lived assertions limit the damage if one is stolen. It also means a badly out of sync clock on the app side will break logins, which is a classic SAML support ticket.

### Real world mapping
Whenever a company says "SSO into our HR system is broken," someone has to read exactly this kind of response. Knowing where the recipient, the time window, and the NameID live is how you debug federation quickly.

---

## Part 2: OIDC and tokens

### Situation
Modern web and mobile apps use OpenID Connect instead of SAML. Instead of an XML document, they get tokens. I wanted to understand what is inside them and why there are two.

### Build
1. Created an OIDC web app in Okta called **Lab OIDC App**. Okta generated a **Client ID** and a **Client Secret** (client authentication set to Client secret).
2. Used the [OpenID Connect Debugger](https://oidcdebugger.com) as a stand in for a real app. It sends the login request and shows what comes back.
3. Requested the scopes `openid`, `profile`, and `email`.

![OIDC app configuration](screenshots/04_oidc_app_configuration_screen.png)
*Screenshot 04, Beginning: Lab OIDC App with its Client ID and an active client secret. The secret value is hidden by Okta.*

### Snag: four errors before the first token

My first login attempt did not return tokens. It returned a red error page. Instead of guessing, I read each message as a clue. Okta's errors are very specific, and each one pointed at exactly one setting. Over about nine minutes I hit four errors in a row, and every fix uncovered the next problem. Okta seems to check things in a fixed order, so I could not see error 4 until I had cleared errors 1 through 3.

**Error 1: the redirect URI was not registered**

![Redirect URI error](screenshots/05_oidc_error_redirect_uri_not_registered.png)
*Screenshot 05, 11:42 PM: `invalid_request`. The `redirect_uri` parameter must be a Login redirect URI in the client app settings.*

The debugger sends the user back to `https://oidcdebugger.com/debug` after login. Okta refuses to send tokens to any address it has not been told about, which stops an attacker from redirecting tokens to a site they control. **Fix:** register that exact URL as a sign in redirect URI on Lab OIDC App.

**Error 2: the app only allowed the authorization code response type**

![Response type error, code only](screenshots/06_oidc_error_response_type_code_only.png)
*Screenshot 06, 11:44 PM: `unsupported_response_type`. Configured response types: [code].*

The redirect error was gone, so the request got further. Now Okta told me exactly what my app allowed: only `code`. The debugger was asking for tokens directly, which is the implicit flow. **Fix:** allow the implicit grant for ID tokens on the app.

**Error 3: the same error, but the list had changed**

![Response type error, code and id_token](screenshots/07_oidc_error_response_type_code_id_token.png)
*Screenshot 07, 11:48 PM: `unsupported_response_type`. Configured response types: [code, id_token].*

This looks like the same error, but the bracket now says `[code, id_token]`. That change is proof my previous fix worked. The request still asked for an access token as well, so the message did not go away. **Fix:** also allow access tokens with the implicit grant.

**Error 4: the user was not assigned to the app**

![User not assigned error](screenshots/08_oidc_error_user_not_assigned.png)
*Screenshot 08, 11:50 PM: `access_denied`. User is not assigned to the client application.*

The setup errors were finished. This one was about me: the app was configured correctly, but my user had no permission to use it. **Fix:** assign my user to Lab OIDC App.

About 30 seconds after that last fix, the login worked. The access token's `iat` claim converts to 10:51 PM local time on the same evening.

| # | Time | Error code | Layer | Root cause | Fix |
|---|---|---|---|---|---|
| 1 | 10:42 PM | `invalid_request` | App settings | Redirect URI not registered | Added the debugger URL as a sign in redirect URI |
| 2 | 10:44 PM | `unsupported_response_type` | App settings | Implicit grant not allowed, only `code` | Allowed ID tokens with the implicit grant |
| 3 | 10:48 PM | `unsupported_response_type` | App settings | Access tokens with the implicit grant still not allowed | Allowed access tokens with the implicit grant |
| 4 | 10:50 PM | `access_denied` | Assignment | My user was not assigned to the app | Assigned my user to the app |

### What happened
After the last fix the debugger reported **Success** and confirmed the returned `state` matched the one it sent. That check protects against forged responses. It then showed me both tokens, already decoded.

![Access token decoded](screenshots/09a_oidc_access_token_decoded.png)
*Screenshot 09a, Middle: the access token with its header and payload decoded.*

![ID token decoded](screenshots/09b_oidc_id_token_decoded.png)
*Screenshot 09b, Middle: the ID token decoded, including the name, email, and how I logged in.*

![POST request details](screenshots/09c_oidc_post_request_details.png)
*Screenshot 09c, End: the raw form body the app received, with `token_type=Bearer`, `expires_in=3600`, and `scope=email profile openid`.*

### Access token vs ID token

In plain English: the **ID token** is a name badge (who you are). The **access token** is a ticket (what you are allowed to do).

| Claim | Access token | ID token | Meaning |
|---|---|---|---|
| `iss` | `https://integrator-1361404.okta.com/oauth2/default` | same | Who issued the token. |
| `aud` | `api://default` | my Client ID | Who the token is meant for. This differs on purpose. |
| `sub` / `uid` | `00u176z4s434jMNK1698` | `00u176z4s434jMNK1698` | My unique Okta user ID. |
| `scp` | `email`, `profile`, `openid` | not present | What the app may access. |
| `name`, `email` | not present | `DeJurnett Norrington`, `dknorrington@zohomail.com` | Who I am. |
| `amr` | not present | `mfa`, `otp`, `pwd`, `okta_verify` | I used a password plus a one time code from Okta Verify. |
| `iat` / `exp` | `1789613470` / `1789617070` | same | Issued and expires. The gap is exactly 3600 seconds, one hour. |
| `nonce` | not present | present | Ties the token to my original request, which blocks replay. |
| `at_hash` | not present | present | A fingerprint of the access token so the two cannot be swapped. |

Both headers show `alg: RS256`, meaning Okta signs with a private key and any app can verify with the public key.

### Engineer notes
* **I used the implicit flow because the debugger makes it easy to see tokens.** It is no longer the recommended choice. Production apps should use the authorization code flow with PKCE. In Screenshot 04 you can see PKCE is not required on this lab app, and I would turn it on for a real one.
* **The `amr` claim is a hidden gem.** It tells an app how strongly the user was authenticated, which is what step up authentication decisions are built on.

### Real world mapping
Redirect URI mismatches, unsupported response types, and "user is not assigned" are classic OIDC integration tickets, and now I have hit all three and know what each looks like. Debugging "user gets a 401 from the API" also comes down to reading an access token: wrong `aud`, missing `scp`, or expired `exp`. I can now do that in under a minute.

---

## Part 3: SCIM provisioning

### Situation
SSO answers "who are you?" But the app still needs an account for you to exist in it. Creating those by hand is slow and error prone. SCIM lets Okta create the account automatically.

### Build
1. Added **Lab SCIM App** from the SCIM 2.0 Test App (Header Auth) template.
2. Started a SCIM 2.0 test server on my machine and exposed it to the internet with an **ngrok** tunnel, so Okta (which lives in the cloud) could reach it.
3. In the app's **Provisioning** tab, entered the tunnel's Base URL and an API token, turned on **Enable API integration**, and left **Import Groups** checked.
4. Clicked **Test API Credentials**.

![SCIM provisioning enabled](screenshots/10_scim_provisioning_enabled.png)
*Screenshot 10, Beginning: Okta confirms "SCIM 2.0 Test App (Header Auth) was verified successfully!" That green banner proves Okta could reach my server and authenticate.*

### Proving it, not trusting the UI
A green banner in one system is not proof of anything in another system. So I asked the SCIM server directly what it had:

```
curl -H "Authorization: Bearer <lab test token>" ^
  https://<my-tunnel>.ngrok-free.dev/scim-identifier/lab-scim/scim/v2/Users
```

### Snag: my user was not showing up

The banner in Screenshot 10 said the connection was verified, so I expected to see my user. I did not.

![First SCIM check, Okta user missing](screenshots/11_scim_first_check_okta_user_missing.png)
*Screenshot 11, 2:04 AM: `totalResults` is 5. All five are sample users that came with the test server. Mine is not in the list.*

![Second SCIM check, Okta user missing](screenshots/12_scim_second_check_okta_user_missing.png)
*Screenshot 12, 2:08 AM: I checked again and the answer was still 5.*

Two checks, four and a half minutes apart, gave the same result, so this was not a timing delay. The green banner had already proved that the tunnel, the Base URL, and the token were all working, because Okta reached the server and authenticated. That pointed me away from the connection and toward what the server did with the request.

**Following the clue**

The test server has a command line tool, so I asked it directly for its own configuration:

```
python scripts/scim_cli.py config get --server-id lab-scim
```

![SCIM server configuration before the fix](screenshots/13_scim_server_config_strict_mode_before_fix.png)
*Screenshot 13, 2:13 AM: the server's configuration. Under `validation_rules`, `strict_mode` is `true` and `allow_unknown_attributes` is `false`.*

In plain English, the server was a strict bouncer with a short guest list. It only knew five user attributes (`userName`, `displayName`, `emails`, `name`, and `active`) and refused any request that carried something else. Okta's push included other attributes, such as `title`, so the server rejected the request and never created my user. Okta's screens still looked healthy because the rejection happened on the other side.

**The fix**
1. Wrote an updated `config.json` with `strict_mode` set to `false` and `allow_unknown_attributes` set to `true`.
2. Pushed it to the server:
   ```
   python scripts/scim_cli.py config update --server-id lab-scim --config-file config.json
   ```
3. Ran `config get` again and confirmed both values had flipped.
4. In Okta, opened Lab SCIM App, went to Assignments, removed my test user, and assigned them again so Okta would retry the push from scratch.
5. Re-ran the same curl command.

About ten minutes after my second check, the command returned six users. Checking the server directly is the only reason I knew anything was wrong, because every screen in Okta looked healthy.

![SCIM users returned by curl](screenshots/14_scim_test_user_auto_created.png)
*Screenshot 14, End: the SCIM server's answer. `totalResults` is 6. Five are sample users that came with the test server, and the sixth is me, created by Okta.*

My record, trimmed:

```json
{
  "userName": "dknorrington@zohomail.com",
  "externalId": "00u176z4s434jMNK1698",
  "name": { "givenName": "DeJurnett", "familyName": "Norrington" },
  "emails": [{ "value": "dknorrington@zohomail.com", "type": "work", "primary": true }],
  "active": true,
  "meta": { "resourceType": "User", "created": "2026-09-16T06:18:10" }
}
```

**The satisfying part:** the `externalId` is `00u176z4s434jMNK1698`. That is the same Okta user ID that appeared as `sub` in my ID token in Part 2. One identity, three protocols, one consistent ID that ties them together.

### Engineer notes
* **There were two valid ways to fix the mismatch.** I could loosen the server, which is what I did in the lab, or I could remove the extra attributes from Okta's attribute mappings under the app's Provisioning settings. In production I would prefer the second, or add the missing attributes to the server's schema, and keep strict validation on. Strict validation is a good default because it catches bad data early.
* `active: true` is the field that matters most for security. When someone leaves, Okta flips it to `false`, which is how deprovisioning works.
* I sent the request with a Bearer token in the `Authorization` header, which is the same authentication style Okta used when it called the server.
* `groups` and `entitlements` are `null` on my record while the sample users have them filled in. That is the gap group based provisioning fills, which leads into Part 4.

### Real world mapping
"Provisioning" in a job description usually means this. When HR marks a new hire, SCIM is what creates the account in Slack, Salesforce, or Zoom without a help desk ticket.

---

## Part 4: Lifecycle Management with a group rule

### Situation
Provisioning one user is nice. Provisioning the right people, based on their role, without anyone lifting a finger, is the real goal. Okta does this with group rules: describe who belongs, and Okta keeps the group correct on its own.

### Build
1. Created a group called **Sales Team Auto** with the description "Auto assigns Sales department Users".
2. Created a rule named **Auto Assign Sales Department**:
   * **If** `user.department equals "Sales"`
   * **Then** assign to **Sales Team Auto**
3. Assigned **Lab SAML App** to the **Sales Team Auto** group, so the app follows the group instead of following individual people.
4. Made sure the rule was **Active**.

![Group rule configuration](screenshots/15_lcm_rule_configuration.png)
*Screenshot 15, Beginning: the rule shows as Active with its If and Then logic.*

### What went right, and how I proved it

This one worked on the first try, and I am not going to dress that up as a troubleshooting story. What I did do is refuse to stop at "it looks right." I checked the result in three separate places:

1. **The rule itself.** Screenshot 15 shows the rule Active with the correct If and Then.
2. **The group.** Screenshot 16 shows the members and the Managed column reading "By rule."
3. **The System Log.** Screenshot 17 shows who did each step and when, which is the only place that proves automation instead of a person clicking.

**If it had not worked, this is where I would look** (my playbook, not something that happened here):

| Symptom | First place I would look | Likely cause |
|---|---|---|
| User is not in the group after the rule is created | Rule status under Directory, Groups, Rules | Rule saved but not activated |
| Wrong users landed in the group | The user's department value on their profile | Spelling or capitalization that does not match the rule exactly |
| User is in the group but has no app | The group's Applications tab and the System Log | App was never assigned to the group |
| Not sure whether a person or automation made a change | The Actor column in the System Log | SystemPrincipal means Okta automation, a User means a person |

### Result

![Sales Team Auto membership](screenshots/16_lcm_group_membership_by_rule.png)
*Screenshot 16, End: Sales Team Auto shows 2 of 2 members, and the Managed column says "By rule Auto Assign Sales Department" for each.*

The **Managed** column is the proof. It shows these two users were placed there by the rule, not by a person clicking "Assign." Their status reads **Pending user action**, which only means they have not finished activating their Okta accounts yet. Group membership does not wait for that.

**Thomas Herns is the interesting one.** His email is `engineering.tester@example.com`, so he started out as an Engineering user. I edited his profile so his department became Sales, and the rule pulled him into the group on its own. That is a real Mover event: the person changed teams and their access changed with them, with no ticket and no manual assignment.

The group itself is assigned **Lab SAML App**. The httpbin app from Part 1 (Lab SAML Live Test) is a separate app.

### Provisioning timing

The Okta System Log gives second level timestamps for the whole chain.

![System Log timing](screenshots/17_lcm_timing_system_log.png)
*Screenshot 17, Timing: the System Log, newest event at the top. The actor column shows who did each step.*

| Time | Event | Actor in the log |
|---|---|---|
| 02:30:02 | Lab SAML App assigned to the Sales Team Auto group | Me |
| 02:30:03 | Jack Dempsey (already in Sales) receives Lab SAML App | Me, as a result of the assignment above |
| 02:32:06 | Thomas Herns profile updated | Me |
| 02:32:06 | Thomas Herns added to Sales Team Auto | Okta System (SystemPrincipal) |
| 02:32:06 | Thomas Herns receives Lab SAML App | Okta System (SystemPrincipal) |

**What the timing shows**
* Assigning an app to a group reached an existing member in **1 second**.
* Changing Thomas's profile, joining the group, and receiving the app all landed in the **same second** (the log only records whole seconds).
* The group and app steps for Thomas were performed by **Okta System**, not a person. That is the proof this is automation and not someone clicking Assign.

### Real world mapping
This is the "Mover" and "Joiner" idea from the JML lifecycle in one rule. When someone's department changes in the HR system, their group changes, and everything assigned to that group follows. The same pattern gets reused for Engineering, Finance, and every other department.

---

## Final result

![Okta applications list](screenshots/18_final_okta_applications_list.png)
*Screenshot 18, End: the Okta Applications page with the lab integrations active: Lab OIDC App, Lab SAML App, Lab SAML Live Test, and Lab SCIM App.*

| Deliverable | Status | Evidence |
|---|---|---|
| SAML SSO app | Working after a form error, signed response captured and decoded | Screenshots 01, 02, 03, and evidence file 01 |
| OIDC app | Working after resolving four errors, both tokens issued and decoded | Screenshots 04 to 08, 09a, 09b, 09c |
| SCIM provisioned app | Working after a missing user issue, user confirmed on the SCIM server | Screenshots 10 to 14 |
| Automatic group rule | Working, 2 users placed by the rule, app access followed within 1 second | Screenshots 15, 16, 17 |

---

## Verification log

The most useful habit in this lab was checking the result in the system that actually holds the data, instead of trusting the screen I configured it on.

| Part | What could have hidden a problem | How I checked | What the evidence showed |
|---|---|---|---|
| SAML | Okta's test button can look fine without proving what the app receives | Posted the response to httpbin and read the raw XML | Status Success, correct NameID, 10 minute window, signed |
| OIDC | Tokens can be issued but carry the wrong audience or scopes | Decoded both tokens and compared `aud`, `scp`, and `amr` | Different audiences as expected, MFA recorded in `amr` (after four setup errors, see Part 2) |
| SCIM | A green banner only proves Okta reached the server, and mine was green while my user was missing | Queried the SCIM server directly with curl, more than once | My user present after the fix, `externalId` matches my Okta user ID. Cause was strict validation on the SCIM server (see Part 3) |
| Group rule | An Active rule does not prove it fired | Checked membership and the System Log actor | Okta System added the user and the app in the same second |

---

## What I would change before calling this production ready

* Use **SAML 2.0 with SHA 256** instead of the SAML 1.1 template with SHA 1.
* Use the **authorization code flow with PKCE** and turn PKCE on for the OIDC app.
* Replace the throwaway test token with a long random secret stored in a secrets manager and rotated on a schedule.
* Replace the ngrok tunnel with a real, permanent HTTPS endpoint.
* Keep strict validation on and fix the attribute mapping instead of turning validation off.
* Back up a server config before replacing it. My update file did not include the custom entitlement type list.
* Add a matching rule for **Leaver** events so access is removed when a department changes or a user is deactivated.
* Enforce MFA with an authentication policy instead of relying on the user having enrolled.

---

## Interview talking points (Problem, Solution, Impact, Learning)

**"Tell me about a project where you worked with SSO."**
* **Problem:** I wanted to understand SSO at the protocol level, not just click through a wizard.
* **Solution:** I connected three apps to Okta using SAML, OIDC, and SCIM, and verified each one by inspecting the raw output: the signed SAML response, the decoded tokens, and the SCIM server's API response.
* **Impact:** I could trace one user ID across all three protocols, which is exactly the skill needed to debug a broken login.
* **Learning:** A green checkmark in the UI is not proof. Verify in the system that actually holds the data.

**"Tell me about a time you troubleshot an integration."**
* **Problem:** A SAML app would not save until I told it where to deliver its assertion. My first OIDC login returned a 400 error instead of tokens. Later, a SCIM user I expected in the target system was missing even though Okta showed a green verification banner.
* **Solution:** For OIDC I read each error message as a clue and fixed one setting at a time: the redirect URI, then two response type settings, then the user assignment. For SCIM I queried the server directly, twice, to confirm the user really was missing, then read the server's own configuration and found strict validation was rejecting attributes Okta sent. I loosened it, reassigned the user, and confirmed the record.
* **Impact:** Four OIDC errors were cleared in about nine minutes, and tokens were issued roughly 30 seconds after the last fix.
* **Learning:** Errors show up in layers, so fix one and read the next. And the system that holds the data is the source of truth, not the screen you configured it on.

**"How does SCIM differ from SSO?"**
SSO proves who you are when you show up. SCIM makes sure your account exists before you arrive and disappears when you leave.

**"What is the difference between an ID token and an access token?"**
The ID token tells the app who the user is and is meant for the app. The access token says what the app may do and is meant for an API. That is why their `aud` values differ.

---

## Resume bullet

> Configured three Okta application integrations in a lab tenant using SAML, OIDC, and SCIM 2.0; validated each with decoded SAML assertions, decoded JWTs, and direct SCIM API calls.
>
> Resolved a SAML application setup error by routing the assertion to a public test endpoint so the raw signed response could be inspected. Diagnosed and resolved four consecutive OIDC authorization errors (redirect URI, response type, and user assignment) by reading Okta's error messages, and traced a missing SCIM user to strict schema validation on the target server by verifying at the destination instead of trusting the Okta UI.
>
> Built a department based group rule that gave users application access within one second of a department change, verified in the Okta System Log.

*Only add a percentage or ticket reduction number if you have a measured manual baseline to compare against.*

---

## Repository layout

```
okta_sso_lifecycle_management/
├── README.md
├── evidence/
│   └── 01_saml_response_decoded.xml
└── screenshots/
    ├── 01_saml_template_required_fields_error.png
    ├── 02_saml_app_configuration_screen.png
    ├── 03_saml_test_login_success.png
    ├── 04_oidc_app_configuration_screen.png
    ├── 05_oidc_error_redirect_uri_not_registered.png
    ├── 06_oidc_error_response_type_code_only.png
    ├── 07_oidc_error_response_type_code_id_token.png
    ├── 08_oidc_error_user_not_assigned.png
    ├── 09a_oidc_access_token_decoded.png
    ├── 09b_oidc_id_token_decoded.png
    ├── 09c_oidc_post_request_details.png
    ├── 10_scim_provisioning_enabled.png
    ├── 11_scim_first_check_okta_user_missing.png
    ├── 12_scim_second_check_okta_user_missing.png
    ├── 13_scim_server_config_strict_mode_before_fix.png
    ├── 14_scim_test_user_auto_created.png
    ├── 15_lcm_rule_configuration.png
    ├── 16_lcm_group_membership_by_rule.png
    ├── 17_lcm_timing_system_log.png
    └── 18_final_okta_applications_list.png
```

*Built as part of the IAM Engineer Mentorship Program, Week 4. This is a lab environment with test data only.*
