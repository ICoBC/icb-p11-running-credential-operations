<!--
author:   ICoBC - International Council on Badges and Credentials
email:    info@icobc.net
version:  1.0.0
language: en
narrator: UK English Female
comment:  A practical course in which credential operations staff learn to issue, correct, expire and revoke credentials, support earners and keep an audit trail, practising on realistic incidents.
@style
:root { --icobc-navy:#02375B; --icobc-orange:#F78222; --icobc-cyan:#5DCAE7; --icobc-lime:#B1CF37; --icobc-mist:#F1F5F8; --icobc-line:#D8E2E9; --icobc-muted:#4F6576; }
body { font-family: "Open Sans", Arial, sans-serif; }
h1, h2, h3, h4 { color: var(--icobc-navy); }
a { color: var(--icobc-navy); }
table th { background: var(--icobc-mist); color: var(--icobc-navy); }
blockquote { border-left: 4px solid var(--icobc-orange); background: var(--icobc-mist); padding: 8px 16px; }
@end
-->

# Running Credential Operations

*Issuing, correcting, expiring and revoking credentials day to day.*

## About this course

**Course ID:** ICB-P11. **Framework alignment:** ICoBC Credentialing Skills Framework (ICSF), skill PLAT "Platforms and integration" (VRITE pillar: Trustworthiness), level L2 "Operate", stage A "Ability".

At this level, a person operates a credential platform: issues, updates and revokes credentials, and resolves routine issues. At the Ability stage you practise this on realistic tasks in a controlled setting. You use a case, a simulation or a sandbox, and you make decisions and record them.

**Who it is for**

- HR and learning technology owners (C3)
- Quality, registry and admissions staff (E3)
- Education IT and credential operations (E4)

**Prerequisite:** ICB-F01 Digital Badges and Credentials Essentials.

**Learning outcomes**

After this course you can:

1. Run issuing batches with checks.
2. Correct, reissue, expire and revoke credentials following a documented procedure.
3. Handle earner support requests.
4. Keep an audit trail.

**Workload:** 5 hours notional learning. This file covers the self-paced part. Live or workshop elements are described as facilitator notes inside the modules.

**Quality focus:** VRITE Trustworthiness and Experience. **AI focus:** chat support for earners, with its scope and escalation rules.

**How it is assessed:** You complete an operations simulation with five incidents and document the actions you take. A person assesses your simulation log with the rubric in "Assessment and badge". The file also contains a final knowledge check for your own practice. Nothing in this file is graded automatically.

**Badge:** "Running Credential Operations (Ability, L2)", alignment code ICSF-PLAT-L2-A. Badge evidence: your simulation log. A badge records that you completed the course tasks. It does not prove competence in any particular job.

| Outcome | Module | How it is assessed |
|---|---|---|
| 1. Run issuing batches with checks | Issuing safely | Module quiz, batch practice, simulation incidents, final knowledge check |
| 2. Correct, reissue, expire and revoke credentials following a documented procedure | Changes and revocation | Module quiz, procedure practice, simulation incidents, final knowledge check |
| 3. Handle earner support requests | Earner support | Module quiz, support practice, simulation incidents, final knowledge check |
| 4. Keep an audit trail | Records and audit | Module quiz, audit practice, simulation log, final knowledge check |
| All outcomes (frame for the work) | The operating model | Module quiz, lifecycle practice, simulation log |

**Standards status** (Status as of November 2026; check before publishing.): Open Badges 3.0 and CLR 2.0 are the current specifications [Established]. Platform support is still uneven, so check the conformance certification of the tools you use. <!-- VERIFY: current conformance certification status of the Open Badges 3.0 and CLR 2.0 conformance programmes before publishing. -->

## The operating model

### Why operations need a model

A credential platform is a system that people run every day. Someone issues a badge, someone else asks for a name change, a third person reports a mistake. Without a shared model, each person solves these cases in their own way. The result is inconsistent decisions, missing records and unhappy earners.

An operating model answers four questions:

- **Who** may do what? These are the roles.
- **What** states can a credential be in? This is the lifecycle.
- **How** are changes made? These are the documented procedures.
- **Where** are decisions recorded? This is the audit trail.

This course follows VRITE Trustworthiness and Experience. Trustworthiness means a verifier can rely on what a credential says. Experience means an earner can get, use and fix their credential without confusion. Daily operations protect both.

### Roles and separation of duties

Keep roles clear, even in a small team. A typical set is:

- **Credential owner:** decides policy and approves exceptions. At a university this is often the registrar or head of quality. In a corporate academy it is the learning and development lead.
- **Operator:** carries out issuing, updates, expiry and revocation following procedures.
- **Approver:** confirms high-impact actions such as revocation or large batches. This is a second person.
- **Support agent:** answers earner requests and hands cases to an operator.
- **Platform administrator:** manages settings, users and integrations, usually in IT.

Where possible, the person who prepares a batch is not the person who approves it. In a team of two, the two people can swap roles. The principle is a second pair of eyes on actions that are hard to undo.

### The credential lifecycle

Every credential moves through states. Names differ between platforms, so map your platform's terms to these generic states.

<svg viewBox="0 0 800 450" width="100%" role="img" xmlns="http://www.w3.org/2000/svg" font-family="Open Sans, Arial, sans-serif" font-size="14">
  <title>Credential lifecycle states</title>
  <desc>Five states of a credential. Draft leads to Issued. Issued leads to Accepted by the earner. Issued or Accepted can lead to Expired or Revoked. A corrected credential is reissued and returns to Issued. Expired and Revoked are end states.</desc>
  <rect x="0" y="0" width="800" height="450" fill="#FFFFFF"/>
  <rect x="30" y="170" width="130" height="60" rx="6" fill="#F1F5F8" stroke="#02375B" stroke-width="2"/>
  <text x="95" y="205" text-anchor="middle" fill="#02375B">Draft</text>
  <rect x="230" y="170" width="130" height="60" rx="6" fill="#5DCAE7" stroke="#02375B" stroke-width="2"/>
  <text x="295" y="205" text-anchor="middle" fill="#02375B">Issued</text>
  <rect x="430" y="170" width="150" height="60" rx="6" fill="#02375B" stroke="#02375B" stroke-width="2"/>
  <text x="505" y="205" text-anchor="middle" fill="#FFFFFF">Accepted by earner</text>
  <rect x="430" y="40" width="150" height="60" rx="6" fill="#B1CF37" stroke="#02375B" stroke-width="2"/>
  <text x="505" y="75" text-anchor="middle" fill="#02375B">Expired</text>
  <rect x="430" y="330" width="150" height="60" rx="6" fill="#F78222" stroke="#02375B" stroke-width="2"/>
  <text x="505" y="365" text-anchor="middle" fill="#02375B">Revoked</text>
  <line x1="160" y1="200" x2="228" y2="200" stroke="#02375B" stroke-width="2"/>
  <polygon points="228,200 218,195 218,205" fill="#02375B"/>
  <line x1="360" y1="200" x2="428" y2="200" stroke="#02375B" stroke-width="2"/>
  <polygon points="428,200 418,195 418,205" fill="#02375B"/>
  <line x1="505" y1="170" x2="505" y2="102" stroke="#4F6576" stroke-width="2"/>
  <polygon points="505,102 500,112 510,112" fill="#4F6576"/>
  <line x1="505" y1="230" x2="505" y2="328" stroke="#4F6576" stroke-width="2"/>
  <polygon points="505,328 500,318 510,318" fill="#4F6576"/>
  <path d="M 295 170 L 295 70 L 428 70" fill="none" stroke="#4F6576" stroke-width="2"/>
  <polygon points="428,70 418,65 418,75" fill="#4F6576"/>
  <path d="M 295 230 L 295 360 L 428 360" fill="none" stroke="#4F6576" stroke-width="2"/>
  <polygon points="428,360 418,355 418,365" fill="#4F6576"/>
  <text x="195" y="190" text-anchor="middle" fill="#4F6576">issue</text>
  <text x="395" y="190" text-anchor="middle" fill="#4F6576">accept</text>
  <text x="330" y="60" fill="#4F6576">end of validity</text>
  <text x="330" y="385" fill="#4F6576">withdrawn</text>
  <path d="M 230 200 C 190 270, 190 270, 230 215" fill="none" stroke="none"/>
  <text x="620" y="205" fill="#4F6576">Correction: reissue</text>
  <text x="620" y="225" fill="#4F6576">a new credential, then</text>
  <text x="620" y="245" fill="#4F6576">withdraw the old one</text>
  <text x="620" y="75" fill="#4F6576">End state</text>
  <text x="620" y="365" fill="#4F6576">End state</text>
</svg>

Two points matter in daily work. First, expired and revoked are end states: a credential does not return to valid. If revocation was wrong, you issue a new credential and record why. Second, a correction usually means a new credential that replaces the old one, with the old one withdrawn and the link between them recorded.

Expiry and revocation mean different things. Expiry is a planned end of validity that was part of the credential from the start. Revocation is an unplanned withdrawal, for example after an error, misconduct or a failed audit.

**Worked example: Mapping platform states at two organisations**

*University setting.* The registry team at a university runs a programme of short professional courses. Its platform shows the states "Pending", "Sent", "Claimed", "Lapsed" and "Withdrawn". The operator, Amara, maps them: Pending is Draft, Sent is Issued, Claimed is Accepted, Lapsed is Expired, Withdrawn is Revoked. She writes this map on page one of the operations procedure so that new staff use the same words.

*Corporate setting.* The HR department of a manufacturing company awards a safety credential that must be renewed every 24 months (illustrative). The credential owner decides that "Expired" is automatic and needs no approval, while "Revoked" always needs a second person. This rule goes into the procedure, so an operator facing a revocation request knows at once that a second approval is required.

**Practice activity: Draw your own lifecycle map**

1. Open the credential platform you use, or the documentation of a platform your organisation is considering. If you have no access, use the two examples above.
2. List every credential state the platform shows.
3. Map each state to Draft, Issued, Accepted, Expired or Revoked.
4. Mark which transitions need a second person at your organisation.
5. Write down one transition that your organisation has no rule for.

Keep this map. You will use it in the simulation.

<details><summary>Facilitator notes</summary>

**Live element (about 30 minutes).** Ask participants to bring their platform's state names on a sheet. In pairs, they compare maps and find the differences. Collect the transitions without a rule on a shared board and agree with the group which are the most urgent to define. The aim is a shared vocabulary, not a perfect map.

</details>

### Check your understanding

**Question 1.** A credential has reached its planned end date and the platform marks it as lapsed. Which generic lifecycle state is this?

[( )] Draft
[( )] Revoked
[(X)] Expired
[( )] Accepted
[[?]] Think about whether the end was planned from the start.
****
Expired is the planned end of validity. Revoked is an unplanned withdrawal. Draft and Accepted are earlier states.
****

**Question 2.** Which statement describes separation of duties?

[( )] The same person prepares and approves every batch to keep control simple.
[(X)] A second person approves actions that are hard to undo, such as revocation or large batches.
[( )] Only IT staff may touch the platform.
[( )] Earners approve their own corrections.
[[?]] The idea is a second pair of eyes.
****
Separation of duties places a second person between preparation and a hard-to-reverse action. It can be done in a small team by swapping roles.
****

**Question 3.** An operator finds that a revoked credential was revoked by mistake. What is the correct approach?

[( )] Change the state back to Issued without a note.
[( )] Delete the credential and the record of the revocation.
[(X)] Issue a new credential, link it to the revoked one and record the reason.
[( )] Ask the earner to claim the revoked credential again.
[[?]] Revoked is an end state.
****
Revoked is an end state. The route back for the earner is a new credential, with the link and the reason recorded so the history stays honest.
****

**Question 4.** Why does the operating model name roles such as operator and approver?

[( )] To add job titles to the organisation chart.
[( )] To make every action need a committee.
[(X)] So that decisions are made by the right people and recorded consistently.
[( )] So that support agents can revoke credentials directly.
[[?]] Consider what goes wrong when everyone decides alone.
****
Named roles make responsibility clear and decisions consistent. They do not call for a committee, and support agents hand cases to operators.
****

## Issuing safely

### Why batches need checks

Issuing is the most visible operation and the one where mistakes spread fastest. A single wrong row in a spreadsheet can send 300 credentials to the wrong people (illustrative). Once earners have accepted them and shared them, a recall is slow and damages trust. Checks before the send button are cheaper than repairs after.

A safe batch follows five steps: prepare, validate, dry run, approve, issue and confirm.

### Prepare and validate the data

The batch file is a list of earners with the data that goes into each credential. Typical fields are the earner's name, email address, the credential template, the award date, an expiry date if the credential expires, and evidence links.

Validate before anything else:

- **Completeness:** no empty required fields.
- **Format:** dates in one format, email addresses with a valid shape, names without stray spaces or broken characters.
- **Duplicates:** the same person listed twice for the same credential.
- **Eligibility:** every person on the list has met the award criteria. The source of truth is the record from the course, programme or assessment system, not the batch file itself.
- **Template match:** the credential template, the issuer details and the validity rule match the programme.
- **Dates:** the award date is not in the future, and the expiry date is after the award date.

Names deserve care. A name issued on a credential should match the earner's identity record, with correct spelling and diacritics. Ask your credential owner who decides in case of doubt.

### Dry run, approval and confirmation

A dry run means testing the batch before the real send. Some platforms offer a preview or a test mode. If yours does not, issue to a small test group such as colleagues, using a test template that cannot be confused with the real one. Check what the earner receives: the email text, the credential page, the verification link and the data shown.

Then ask the approver to check three things: the batch size against the expected number, a sample of rows against the source record, and the template and dates. The approver signs off in writing, in a place the audit trail captures.

After issuing, confirm:

- The count of issued credentials equals the count approved.
- Failures and bounced emails are listed and followed up.
- A sample of credentials opens correctly and verifies.
- The batch log is saved: who prepared it, who approved it, when it ran, how many items, the result.

### When something goes wrong in a batch

If you notice an error while a batch runs, stop it if the platform allows. Record what was already sent. Do not try to fix it quietly. Report it to the credential owner and follow the procedure for correction and revocation, which the next module covers.

**Worked example: Issuing a batch after a short course**

*Training provider setting.* A college's continuing education unit finishes a six-week data skills course with 42 participants (illustrative). The operator, Jonas, exports the pass list from the assessment system and prepares the batch file. His validation finds two problems: one participant appears twice, and one email address has a typing error. He corrects both against the source record, not from memory. The approver, Elin, checks the count (41 after removing the duplicate), compares five random rows with the pass list and confirms the template and the expiry rule: this credential does not expire. Jonas runs a dry run to two colleagues, checks the credential page, then issues the batch. He confirms 41 issued, one bounce, follows up the bounce and saves the batch log.

*Corporate setting.* A corporate academy issues an annual compliance credential with a 12-month validity. The operator notices that the expiry dates in the batch file were copied from last year's file and fall before the award date. The validation step catches this. The batch is held, the dates are recalculated by rule (award date plus 12 months) and the approver signs off the corrected file.

**Practice activity: Validate a batch file**

Here is a small batch extract. Numbers and names are invented for practice.

| Row | Name | Email | Template | Award date | Expiry date | Criteria met |
|---|---|---|---|---|---|---|
| 1 | Sara Okafor | sara.okafor@example.org | Safety basics | 2026-11-04 | 2027-11-04 | Yes |
| 2 | Mark Ellison | mark.ellison@example | Safety basics | 2026-11-04 | 2027-11-04 | Yes |
| 3 | Sara Okafor | sara.okafor@example.org | Safety basics | 2026-11-04 | 2027-11-04 | Yes |
| 4 | Li Wen | li.wen@example.org | Safety advanced | 2026-11-04 | 2026-05-04 | Yes |
| 5 | Priya Nair | priya.nair@example.org | Safety basics | 2026-12-20 | 2027-12-20 | No |

1. List every problem you find, with the row number.
2. For each problem, decide: fix it yourself, ask the credential owner, or remove the row from the batch.
3. Write a one-line note for the batch log for each decision.
4. State what you would check at the dry run step.

Check yourself: you should find an invalid email domain (row 2), a duplicate (rows 1 and 3), a template that does not match the programme if the batch is for the basic course (row 4), an expiry date before the award date (row 4), and a future award date plus unmet criteria (row 5).

<details><summary>Facilitator notes</summary>

**Live element (about 45 minutes).** Give each pair a different version of the batch extract with other planted errors. Pairs swap files, find the errors and write the batch log notes. Debrief: which errors would a platform check automatically and which need a human. Stress that the source record settles doubts, and that unclear cases go to the credential owner.

</details>

### Check your understanding

**Question 1.** Which source settles whether a person is eligible for a credential in a batch?

[( )] The batch file prepared by the operator.
[( )] The earner's own message.
[(X)] The record from the course, programme or assessment system.
[( )] The previous batch file.
[[?]] The batch file is a copy, not the original record.
****
The batch file is a copy. Eligibility comes from the record of the programme or assessment, which is the source of truth.
****

**Question 2.** What is the main purpose of a dry run?

[( )] To make the batch faster.
[(X)] To see what earners will receive before real credentials are sent.
[( )] To replace the approver's sign-off.
[( )] To test the earners' devices.
[[?]] It happens before the real send.
****
A dry run shows the email, the credential page and the verification link before the real issue. It does not replace approval.
****

**Question 3.** Row 7 of a batch has an expiry date earlier than its award date. What should the operator do?

[( )] Issue it and fix it later if the earner complains.
[(X)] Hold the row, check the validity rule and correct the date against the programme rule.
[( )] Delete the expiry date so that the credential never expires.
[( )] Swap the two dates without asking anyone.
[[?]] Deleting or swapping can create a new error.
****
The date should come from the programme's validity rule. Holding the row and correcting it by rule avoids both the original error and a new one.
****

**Question 4.** You notice an error halfway through a running batch. What is the best first step?

[( )] Let it finish and tell nobody.
[(X)] Stop the batch if the platform allows, record what was already sent and report to the credential owner.
[( )] Delete all credentials sent so far without a record.
[( )] Reissue the whole batch immediately.
[[?]] Limit the damage first, then report.
****
Stopping limits the spread. Recording what was sent and reporting it lets the team follow the documented procedure for correction.
****

**Question 5.** What belongs in a batch log?

[( )] Only the number of credentials issued.
[( )] Only the name of the approver.
[(X)] Who prepared and approved the batch, when it ran, how many items and the result, including failures.
[( )] The earners' passwords.
[[?]] A stranger should be able to reconstruct what happened.
****
The log lets someone else understand later who did what and what the outcome was. Passwords have no place in it.
****

## Changes and revocation

### Choosing the right action

When something is wrong with a credential, the operator chooses between four actions. Each has a different effect.

| Action | What it does | Typical reason |
|---|---|---|
| Update | Changes a detail on the existing credential | Small data fix, for example a typo in a name, if your platform and policy allow it |
| Reissue | Issues a new credential and withdraws the old one | Wrong data that the earner or verifier relies on, such as a wrong award date |
| Expire | Ends validity at the planned date | The credential had a validity period |
| Revoke | Withdraws the credential with immediate effect | Error in award, misconduct, failed audit, fraud finding |

Some platforms cannot change an issued credential at all, because the issued data is fixed so that verifiers can trust it. In that case, every correction is a reissue. Know what your platform does and write it into the procedure. <!-- VERIFY: how credential updates, reissue and status or revocation are handled in Open Badges 3.0 and in the platform used, before publishing platform-specific guidance. -->

### The documented procedure

A documented procedure turns a judgement call into a repeatable process. A good procedure for changes has these elements:

1. **Request:** who may ask, and how. The request states the credential, the reason and the evidence.
2. **Verify identity and facts:** confirm the requester is the earner or an authorised person, and check the claim against the source record.
3. **Decide the action:** use a decision table such as the one above.
4. **Approve:** a second person for reissue after acceptance, for revocation and for any exception.
5. **Execute:** carry out the action on the platform.
6. **Notify:** tell the earner, and where policy requires it, the employer or sponsor.
7. **Record:** write the case record: who requested, who decided, what was done, when and why.

Neutral language matters in notices. Say what happened and what the earner can do next. Avoid blame in the message and put the detail of an investigation in the internal record only.

### Revocation with care

Revocation affects a person's reputation and sometimes their job. Treat it with extra care:

- Revoke only on documented grounds that your policy lists.
- Check the facts first. A claim in an email is not evidence.
- Use a second approver.
- Tell the earner the reason in plain terms and name the route to appeal or ask questions, if your policy has one. <!-- VERIFY: any legal duties on notice, appeal or data handling that apply in the organisation's jurisdiction; this course gives no legal advice. -->
- Record the revocation reason in the form your platform supports, so that a verifier who checks the credential sees that it is withdrawn.

If your credential owner decides that a revocation was wrong, the route back is a new credential, as the lifecycle in the first module shows.

### Corrections that stay honest

A correction should leave a trail. If you replace a credential, the record should show the old credential, the new credential, the reason and the approver. Do not delete the old record. A history that shows a correction is more trustworthy than one that looks perfect.

**Worked example: A wrong award date and a revocation request**

*University setting.* An earner, Tomas, writes to the registry. His credential for a leadership short course shows an award date in the wrong month. The operator checks the course record and confirms that the date is wrong. The platform does not allow edits to issued credentials, so the decision table gives "reissue". The approver agrees. The operator issues a new credential with the right date, withdraws the old one with the reason "data correction", notifies Tomas with a short, neutral message and records the case: request, evidence, decision, approver, old and new credential identifiers.

*Corporate setting.* A manager at a company asks the HR credential team to revoke a team member's internal credential because "she did not really do the work". The operator does not act on the claim alone. Under the procedure, revocation needs documented grounds. The operator opens a case, asks the manager for specific evidence and passes the matter to the credential owner. The credential owner finds no grounds under the policy and declines. The record shows the request, the answer and the reason.

**Practice activity: Decide the action and write the case record**

Read the three cases below. Names are invented.

- **Case A.** An earner reports that her family name is misspelled on her credential. The source record shows the correct spelling. The credential was accepted two weeks ago.
- **Case B.** An audit shows that a learner was awarded a credential although the final assessment was not passed. The error came from a wrong row in a batch.
- **Case C.** A credential for a first aid course shows a validity period of 36 months, but the course rules say 24 months. Eleven credentials were issued with this validity.

For each case:

1. Choose the action: update, reissue, expire or revoke. Give a one-sentence reason.
2. State who must approve.
3. Write a two-sentence neutral notice to the earner.
4. Write a case record with five fields: request, evidence, decision, approver, date.

Check yourself: Case A is a reissue or an update, depending on what your platform allows. Case B points to revocation, after the facts are checked and approved, with a neutral notice and a route to re-assess. Case C needs a decision from the credential owner on all eleven credentials, since a rule error affects a group. Look at what the owner decides: reissue with the correct period, or keep with a recorded exception.

<details><summary>Facilitator notes</summary>

**Live element (about 60 minutes).** Run a role-play in groups of four: requester, operator, approver, observer. Use the three cases and rotate roles. The observer notes whether each step of the procedure took place and whether the notice used neutral language. In the debrief, ask which step people skipped under time pressure and why.

</details>

### Check your understanding

**Question 1.** A platform does not allow edits to issued credentials. An earner's award date is wrong. Which action fits?

[( )] Update the date silently in the database.
[(X)] Reissue a new credential with the right date and withdraw the old one with a recorded reason.
[( )] Revoke the credential and tell the earner to start the course again.
[( )] Let the credential expire.
[[?]] The issued data is fixed, so the fix is a new credential.
****
When issued data cannot be changed, a correction is a reissue. The old credential is withdrawn and the link and the reason are recorded.
****

**Question 2.** A manager asks you by email to revoke a colleague's credential because the colleague "did not do the work". What is the best response?

[( )] Revoke it at once to avoid conflict.
[( )] Ignore the email.
[(X)] Open a case, ask for specific evidence and pass it to the credential owner under the procedure.
[( )] Ask the colleague to give back the credential.
[[?]] A claim is not evidence, and revocation needs documented grounds.
****
Revocation needs documented grounds, a fact check and a second approver. Opening a case and escalating keeps the decision with the right person.
****

**Question 3.** What is the difference between expiry and revocation?

[( )] There is none.
[( )] Expiry is for errors and revocation is for planned ends.
[(X)] Expiry is a planned end of validity, and revocation is an unplanned withdrawal with immediate effect.
[( )] Expiry needs a second approver and revocation does not.
[[?]] Think about which one was part of the credential from the start.
****
Expiry follows a validity rule set at issue. Revocation withdraws a credential for reasons such as error or misconduct.
****

**Question 4.** Eleven credentials were issued with a wrong validity period because of a rule error. What should the operator do first?

[( )] Reissue all eleven at once without telling anyone.
[( )] Ignore it until an earner complains.
[(X)] Report to the credential owner, who decides how to correct the group and records the decision.
[( )] Revoke all eleven.
[[?]] A group error is a policy question, not only a data fix.
****
A rule error affects a group, so the credential owner decides the remedy. The operator documents the finding and carries out the approved action.
****

**Question 5.** Why keep the old record after a correction?

[( )] To hide the mistake from verifiers.
[( )] Because deleting records is slow.
[(X)] So that the history shows what changed, why and who approved it.
[( )] To let earners use both credentials.
[[?]] A visible correction supports trust.
****
A trail that shows the correction is more trustworthy than a history that looks perfect. It lets a reviewer reconstruct events.
****

## Earner support

### What earners ask

Earners contact operations for a small set of reasons. Knowing them helps you answer quickly and consistently:

- **Not received:** the email did not arrive, or went to spam.
- **Cannot claim or log in:** problems with accounts or links.
- **Wrong data:** a name, date or title is wrong.
- **Sharing and use:** how to add the credential to a profile, a CV or a wallet, and how a verifier checks it.
- **Expiry and renewal:** when it ends and what to do next.
- **Withdrawal:** a credential is revoked, and the earner wants to know why.
- **Privacy:** what data the credential shows and who sees it.

Experience is a VRITE quality focus. A good support answer is quick, clear, polite and gives the next step. A bad one makes the earner chase.

### Triage: handle, route or escalate

Not every request is for the first line. A simple triage flow helps.

<svg viewBox="0 0 800 450" width="100%" role="img" xmlns="http://www.w3.org/2000/svg" font-family="Open Sans, Arial, sans-serif" font-size="14">
  <title>Incident triage flow</title>
  <desc>A request arrives and the agent checks identity. If identity is not confirmed, the agent asks for verification. Routine requests are answered with a standard reply. Data changes go to an operator under the procedure. Revocation, legal, privacy or complaint cases go to the credential owner. Every path ends with a case record.</desc>
  <rect x="0" y="0" width="800" height="450" fill="#FFFFFF"/>
  <rect x="320" y="20" width="160" height="50" rx="6" fill="#02375B" stroke="#02375B" stroke-width="2"/>
  <text x="400" y="50" text-anchor="middle" fill="#FFFFFF">Request arrives</text>
  <rect x="300" y="110" width="200" height="50" rx="6" fill="#F1F5F8" stroke="#02375B" stroke-width="2"/>
  <text x="400" y="140" text-anchor="middle" fill="#02375B">Check who is asking</text>
  <rect x="40" y="230" width="200" height="70" rx="6" fill="#5DCAE7" stroke="#02375B" stroke-width="2"/>
  <text x="140" y="260" text-anchor="middle" fill="#02375B">Routine question</text>
  <text x="140" y="280" text-anchor="middle" fill="#02375B">Answer with standard reply</text>
  <rect x="300" y="230" width="200" height="70" rx="6" fill="#5DCAE7" stroke="#02375B" stroke-width="2"/>
  <text x="400" y="260" text-anchor="middle" fill="#02375B">Data or status change</text>
  <text x="400" y="280" text-anchor="middle" fill="#02375B">Operator, documented procedure</text>
  <rect x="560" y="230" width="200" height="70" rx="6" fill="#F78222" stroke="#02375B" stroke-width="2"/>
  <text x="660" y="255" text-anchor="middle" fill="#02375B">Revocation, privacy,</text>
  <text x="660" y="275" text-anchor="middle" fill="#02375B">legal or complaint: owner</text>
  <rect x="280" y="370" width="240" height="50" rx="6" fill="#B1CF37" stroke="#02375B" stroke-width="2"/>
  <text x="400" y="400" text-anchor="middle" fill="#02375B">Write the case record</text>
  <line x1="400" y1="70" x2="400" y2="108" stroke="#02375B" stroke-width="2"/>
  <polygon points="400,108 395,98 405,98" fill="#02375B"/>
  <line x1="400" y1="160" x2="400" y2="190" stroke="#02375B" stroke-width="2"/>
  <line x1="140" y1="190" x2="660" y2="190" stroke="#02375B" stroke-width="2"/>
  <line x1="140" y1="190" x2="140" y2="228" stroke="#02375B" stroke-width="2"/>
  <polygon points="140,228 135,218 145,218" fill="#02375B"/>
  <line x1="400" y1="190" x2="400" y2="228" stroke="#02375B" stroke-width="2"/>
  <polygon points="400,228 395,218 405,218" fill="#02375B"/>
  <line x1="660" y1="190" x2="660" y2="228" stroke="#02375B" stroke-width="2"/>
  <polygon points="660,228 655,218 665,218" fill="#02375B"/>
  <line x1="140" y1="300" x2="140" y2="335" stroke="#4F6576" stroke-width="2"/>
  <line x1="400" y1="300" x2="400" y2="368" stroke="#4F6576" stroke-width="2"/>
  <line x1="660" y1="300" x2="660" y2="335" stroke="#4F6576" stroke-width="2"/>
  <line x1="140" y1="335" x2="660" y2="335" stroke="#4F6576" stroke-width="2"/>
  <polygon points="400,368 395,358 405,358" fill="#4F6576"/>
  <text x="520" y="150" fill="#4F6576">If identity is unclear, ask for verification first</text>
</svg>

The first step is always to establish who is asking. Someone who claims to be the earner may not be. Do not share personal data or change a credential for an unverified person. Your procedure states what counts as verification, for example a reply from the registered email address.

### Writing good answers

A good reply has five parts: acknowledge, answer, give the next step, say when to expect a result and name who handles it. Keep it short and use plain words. Standard replies for the common cases save time and keep quality even. Keep them in a shared place and review them each term or quarter.

### Chat support and AI: scope and escalation

Many organisations offer chat support for earners, and some use an AI assistant for the first answer. If your organisation does this, the operations team defines its scope and escalation, and checks it. These points apply whatever tool is used. <!-- VERIFY: any legal duties on automated assistants, disclosure and data protection in the organisation's jurisdiction; this course gives no legal advice. -->

**In scope** for a chat assistant, as a rule: answers drawn from approved help text, such as how to claim, how to share, how verification works and what the status of a request is.

**Out of scope**, always handed to a person: changes to a credential, revocation and its reasons, disputes and complaints, privacy requests, anything about a person's job or legal position, and any case where the earner is distressed or the identity is unclear.

**Escalation rules** to define in writing:

- The assistant says clearly that it is an automated assistant and offers a route to a person.
- It hands over the case with a summary, so the earner does not repeat the story.
- It never promises a result that only an operator or owner can decide, such as "your credential will be corrected".
- It does not give legal advice or guess at reasons for a revocation.
- Staff review a sample of conversations regularly and update the approved help text from what they find.

An assistant can make mistakes. The operations team remains responsible for what earners are told.

**Worked example: Handling three support messages**

*University setting.* The registry's shared inbox receives three messages in one morning. First, an earner writes that she cannot find her credential email. The agent checks that the address in the record is correct, sees a typo, and does not change it: the correction is a data change, so it goes to the operator, who changes the address under the procedure and resends the credential after verifying the earner's identity. Second, an earner asks how to add the credential to a professional profile. The agent sends the standard reply. Third, an earner writes angrily that his credential has been withdrawn and demands the name of the person who decided. The agent does not give reasons. They acknowledge the message, say that the credential owner will reply within the agreed time, and escalate with a summary.

*Corporate setting.* The academy's chat assistant is set up with approved help text on claiming and sharing. An employee asks it whether his expired safety credential will cost him his job. The assistant is configured to hand this to a person: it says that it cannot advise on employment questions, offers to pass the case to the HR credential team and sends a summary. An HR agent replies the same day with the renewal steps and refers the employment question to the line manager and HR business partner.

**Practice activity: Triage and reply**

Here are four messages. Names are invented.

1. "I never got my badge email. Can you send it again to my private address, jane.k@example.org?" (The record has a different address.)
2. "How can a recruiter check that my credential is real?"
3. "You have wrongly taken my credential away. I will contact a lawyer."
4. A chat assistant conversation summary: "Earner asks whether the assistant can change the spelling of her surname. The assistant answered that it can, and that the change will be done today."

For each:

1. Decide: answer, route to operator, or escalate to owner.
2. Say what you must check first.
3. Write a reply of no more than five lines using the five-part structure.
4. For message 4, say what went wrong with the assistant's answer and what you would change in its scope rules.

Check yourself: message 1 needs identity verification before any change of address. Message 2 is a routine answer. Message 3 goes to the credential owner, with no reasons or promises from you. In message 4 the assistant promised a result and claimed a power it should not have, so tighten the scope and add a handover rule.

<details><summary>Facilitator notes</summary>

**Live element (about 45 minutes).** Collect real, anonymised support messages from participants' organisations beforehand. In groups, sort them into answer, route and escalate, then write a standard reply for the three most frequent types. Discuss where an AI assistant could help and where it must stop. Ask each group to write three escalation rules for its own organisation.

</details>

### Check your understanding

**Question 1.** An unverified person asks you to change the email address on an earner's record. What do you do first?

[( )] Change it, since they know the earner's name.
[(X)] Verify identity according to the procedure before any change.
[( )] Refuse and close the case without a reply.
[( )] Ask the earner's manager to confirm by chat.
[[?]] The first step in the triage flow is to check who is asking.
****
Identity comes first. Without it you risk giving someone else control of the earner's credential or personal data.
****

**Question 2.** Which request should a chat assistant hand to a person?

[( )] How to add the credential to a profile.
[( )] How a recruiter verifies a credential.
[(X)] A complaint about a revoked credential.
[( )] Where to find the help page on claiming.
[[?]] Look for a decision that only staff can make.
****
Complaints and revocation reasons need a human decision. The other requests are routine help text.
****

**Question 3.** Which reply to an angry earner about a withdrawn credential fits the procedure?

[( )] "We will correct this today."
[( )] "The decision was probably wrong, we expect to restore it."
[(X)] "We have received your message. The credential owner will reply by the agreed date. Your case number is below."
[( )] "Please contact a lawyer."
[[?]] Do not promise results that others decide.
****
The reply acknowledges, names who handles it, says when and avoids promises or guesses about the decision.
****

**Question 4.** What makes a good standard reply?

[( )] It is long and covers every possible case.
[(X)] It acknowledges, answers, gives the next step, says when to expect a result and names who handles it.
[( )] It avoids naming a next step.
[( )] It uses technical terms to sound precise.
[[?]] Think of what the earner needs after reading.
****
The five parts leave the earner informed and with a clear next step. Short and plain wording helps.
****

## Records and audit

### Why the audit trail matters

An audit trail is the record that lets someone else understand what happened, long after the event. It supports three needs:

- **Trust:** a verifier or partner can ask how a credential came to exist or be withdrawn, and the answer is documented.
- **Fairness:** an earner who appeals can see the decision path.
- **Learning:** the team sees patterns, such as the same batch error twice, and fixes the cause.

An audit trail is part of Trustworthiness in VRITE. Without it, the other controls in this course cannot be shown to have worked.

### What to record

For each action, record at least:

- **What** was done: the action, the credential or batch, the identifiers.
- **Who** requested, decided, approved and executed.
- **When**: the date and time of each step.
- **Why**: the reason, with the evidence or its location.
- **Result**: what the earner and any other party were told.

Platforms often keep a system log of actions. Check what yours captures and what it does not. A system log shows that a revocation happened. It does not show why. The case record adds the reason and the evidence.

### Good records

Good records are:

- **Complete:** all five parts above.
- **Timely:** written when the action happens, not weeks later.
- **Factual:** based on evidence, with no speculation about people.
- **Findable:** one case number links request, decision, action and message.
- **Protected:** access limited to those who need it, and kept for the period your policy sets. <!-- VERIFY: retention periods and data protection rules that apply to credential records in the organisation's jurisdiction; this course gives no legal advice. -->

Personal data in records follows your organisation's data protection rules. Write only what you need.

### Reconciliation and review

Do regular checks that compare records with reality:

- **Batch reconciliation:** the number issued matches the number approved.
- **Status check:** a sample of credentials on the platform shows the state that the case record says.
- **Expiry watch:** a list of credentials that will expire soon, so earners get notice and renewals are planned.
- **Open cases:** a list of cases with no closure, reviewed each week.
- **Incident review:** after any significant error, a short review: what happened, the cause, what changes.

These checks make the trail useful, because they show whether the records match the platform.

### The simulation log

Your badge evidence is a simulation log. It is an audit trail of your own actions in the five incidents of the simulation. It follows the same logic as an operational case record. The assessment section gives the format.

**Worked example: Reconstructing an incident from the record**

*Training provider setting.* Six months after a batch, a partner employer asks a college why a credential for one of its staff was withdrawn. The operations lead opens the case. The record shows the request from the audit team, the evidence (the assessment record with a failing mark), the decision of the credential owner, the approver, the date of revocation, the reason code and the notice sent to the earner. The lead replies in one working day with the facts the partner is entitled to know, as policy allows, and does not share more personal data than needed.

*Corporate setting.* An internal audit at a company asks for proof that all expired compliance credentials in the last quarter were handled properly. The HR credential team runs the expiry list, compares it with the notices sent and finds that 6 of 80 (illustrative) earners did not get a reminder because their email addresses were out of date. The team records the finding, corrects the addresses under the procedure and adds an address check to the quarterly routine.

**Practice activity: Write a case record and a review**

Use the incident below. Names are invented.

*On 12 November 2026, the operator Mira discovers that a batch of 25 credentials issued on 10 November used the wrong template: a "Level 2" title instead of "Level 1". The approver, Henrik, had signed off a sample that did not include these rows. The credential owner decides to reissue all 25 with the right template, after the earners are notified. Reissue is done on 13 November.*

1. Write the case record with the fields: case number, request or trigger, evidence, decision, approver, actions with dates, message to earners, result.
2. Write a four-line incident review: what happened, the cause, what changes in the procedure, who owns the change.
3. List two reconciliation checks that would have caught the error earlier.

Check yourself: the cause is not only one person's sign-off but a sample that did not cover the template field for every row. Possible changes include checking the template on the full batch and adding the template to the dry-run checklist.

<details><summary>Facilitator notes</summary>

**Live element (about 45 minutes).** Hand out three anonymised case records of different quality: one complete, one missing the reason, one written weeks later with speculation. Groups mark each against the five-part list and rewrite the weakest one. Then run a short session on the simulation log format and answer questions about the assessment task. Remind participants that the assessor reads the log, not the platform.

</details>

### Check your understanding

**Question 1.** Which item does a system log typically not show?

[( )] That a revocation took place.
[( )] The time of the action.
[(X)] The reason and the evidence for the decision.
[( )] The credential identifier.
[[?]] A system log records events, not the thinking behind them.
****
A system log records what happened and when. The case record adds the reason, the evidence and the people who decided.
****

**Question 2.** When should a case record be written?

[( )] At the end of the term.
[( )] Only if an earner complains.
[(X)] When the action happens, so the record is timely.
[( )] After the audit announces a date.
[[?]] Memory fades quickly.
****
A timely record is more accurate and complete. Late records often miss details or add guesses.
****

**Question 3.** What does batch reconciliation check?

[( )] That the earners like the credential.
[(X)] That the number issued matches the number approved, and that failures are followed up.
[( )] That the template looks attractive.
[( )] That the approver is available.
[[?]] It compares two counts.
****
Reconciliation compares what was approved with what was issued, and lists differences such as failed sends.
****

**Question 4.** Which wording suits a case record?

[( )] "The earner clearly cheated."
[(X)] "The assessment record shows a failing mark in the final test. The credential owner decided to revoke on 12 November 2026."
[( )] "Probably a mistake by IT."
[( )] "Everyone knows what happened."
[[?]] Records state facts and cite evidence.
****
Good records are factual and evidence-based. They avoid speculation about people or causes that were not established.
****

## Assessment and badge

### The task: operations simulation with five incidents

You will work through an operations simulation with five incidents and document the actions you take. The simulation runs in a sandbox, a case pack or a facilitated session, as set up by your course provider.

**Incident types** (the order and details come from your provider's pack):

1. A batch to prepare and issue, with planted data problems.
2. A correction or reissue request from an earner.
3. A revocation request that needs a decision on grounds and approval.
4. An expiry event, including notices and renewal.
5. An earner support case that includes a chat assistant or an escalation question.

For each incident, record in your simulation log:

- The incident number and your reading of the situation.
- The checks you made and what they showed.
- The action you took, or the route you chose, and why.
- Who you would involve, and what approval you would seek.
- The message to the earner or other party.
- The case record, written as in the Records and audit module.
- A short note on what you would change in the procedure.

**Evidence submitted for the badge:** your simulation log, as one document. Do not include real personal data. Use only simulation or invented data.

**Assessment:** a person assesses the log with the rubric below. This file does not grade the task.

### Rubric

Each criterion is rated on four levels: 1 Not yet, 2 Developing, 3 Secure, 4 Strong.

| Criterion | 1 Not yet | 2 Developing | 3 Secure | 4 Strong |
|---|---|---|---|---|
| Batch checks (outcome 1) | Few or no checks, errors remain | Some checks, some errors missed | Validation, dry run and approval done, errors found and handled | As Secure, plus a reconciliation and a note on preventing the error |
| Procedure for change and revocation (outcome 2) | Action chosen without grounds or approval | Right action, steps or approval missing | Right action, documented steps, approval and neutral notice | As Secure, plus handling of group impact and a link between old and new credentials |
| Earner support (outcome 3) | Reply unclear, shares data without checks, or promises results | Reply helpful but identity, scope or escalation is weak | Identity checked, clear five-part reply, correct escalation | As Secure, plus well-set scope and handover rules for chat support |
| Audit trail (outcome 4) | Records missing or without reasons | Records partial or late in tone and detail | Complete, factual, findable case records for each incident | As Secure, plus an incident review and reconciliation checks |
| Judgement and fairness (Trustworthiness and Experience) | Decisions careless or harsh without grounds | Decisions reasonable but not explained | Decisions explained, fair, within policy | As Secure, plus spotting policy gaps and proposing changes |

### Pass rule

To earn the badge "Running Credential Operations (Ability, L2)" (ICSF-PLAT-L2-A):

- All five incidents are documented in the simulation log.
- No criterion is rated at level 1.
- At least three of the five criteria are rated level 3 or higher.
- Where a criterion is rated 2, the assessor gives written feedback, and you may resubmit the affected incidents once.

A badge records that you completed these tasks to the standard of this rubric. It does not prove competence in any particular job.

### Final knowledge check

This check is for your own practice before you submit the log. It is separate from the assessed task.

**Question 1.** A batch file shows 120 rows, but the approved list has 118. What should you do before issuing?

[( )] Issue all 120 and delete the extra two later.
[( )] Issue the first 118 rows in the file.
[(X)] Find the two extra rows, check them against the source record and correct the batch before approval.
[( )] Ask the earners which list is right.
[[?]] The source record settles doubts.
****
Differences between the file and the approved list are resolved against the source record before the approver signs off. Issuing first and deleting later spreads the error.
****

**Question 2.** What is the purpose of a dry run (outcome 1)?

[( )] To speed up the real send.
[(X)] To inspect what earners will receive before the real batch goes out.
[( )] To replace the approver.
[( )] To test the earners' email providers.
[[?]] It comes before the real issue.
****
A dry run lets you check the email, credential page and verification link before real credentials exist.
****

**Question 3.** After a batch has run, which check confirms that it completed correctly (outcome 1)?

[( )] The earners' thanks.
[(X)] The issued count equals the approved count, failures are followed up, and a sample of credentials verifies.
[( )] The approver's holiday status.
[( )] The number of emails sent by support.
[[?]] Compare counts and sample the results.
****
Confirmation compares the issued count with the approved count, follows up failures and samples credentials. The batch log records the result.
****

**Question 4.** A credential was issued with a wrong award date, and the platform cannot edit issued credentials. What is the right action (outcome 2)?

[( )] Edit the date in the background.
[( )] Revoke it and give no replacement.
[(X)] Reissue with the right date, withdraw the old credential with a recorded reason and notify the earner.
[( )] Leave it, since the date is minor.
[[?]] A correction means a new credential when issued data is fixed.
****
Reissue keeps the history honest. The old credential is withdrawn, the link to the new one is recorded, and the earner is told.
****

**Question 5.** Which of these is a documented ground suited to revocation (outcome 2)?

[( )] A manager's opinion by email.
[( )] A rumour among colleagues.
[(X)] An assessment record that shows the award criteria were not met.
[( )] An earner's change of job.
[[?]] Grounds are facts you can show.
****
Revocation needs grounds listed in policy and shown by evidence, such as an assessment record. Opinions and rumours do not qualify.
****

**Question 6.** What is the main difference between expiry and revocation (outcome 2)?

[( )] Expiry needs an investigation.
[( )] Revocation is automatic and expiry is not.
[(X)] Expiry is a planned end of validity, and revocation is an unplanned withdrawal.
[( )] There is no difference.
[[?]] Which one was set at issue?
****
Expiry follows the validity rule given when the credential was issued. Revocation withdraws a credential for reasons such as error or misconduct.
****

**Question 7.** An earner writes that she never received her credential and asks you to send it to a new address. What is your first step (outcome 3)?

[( )] Send it to the new address.
[(X)] Verify identity according to the procedure before any change.
[( )] Tell her to wait a month.
[( )] Forward the request to her employer.
[[?]] Check who is asking before changing data.
****
A change of address without verification could hand the credential to someone else. Verification comes first, then the data change follows the procedure.
****

**Question 8.** Which request should an AI chat assistant pass to a person (outcome 3)?

[( )] How to share a credential on a profile.
[( )] How a verifier checks a credential.
[(X)] A complaint about a withdrawn credential.
[( )] Where to find the claim instructions.
[[?]] Complaints and decisions need people.
****
Complaints and decisions about revocation are outside a chat assistant's scope. It hands them over with a summary and does not promise results.
****

**Question 9.** What should a chat assistant never do (outcome 3)?

[( )] Say that it is an automated assistant.
[( )] Offer a route to a person.
[(X)] Promise a result that only staff can decide, such as correcting a credential.
[( )] Use approved help text.
[[?]] Think about promises.
****
Promising a result takes a decision away from the operator or owner and may mislead the earner. Clear disclosure, a route to a person and approved text are all good practice.
****

**Question 10.** Which record entry is most useful for an audit trail (outcome 4)?

[( )] "Fixed."
[(X)] "Case 2026-114: credential revoked on 12 November 2026 by operator M, approved by owner H, reason: failed final assessment per record A-77; earner notified the same day."
[( )] "Revoked because the earner is lazy."
[( )] "Done, see email."
[[?]] It names who, what, when, why and result.
****
A good entry names the case, the action, the date, the people, the reason with its evidence and the message sent. The other entries lack facts or add opinion.
****

## Sources and further reading

Status as of November 2026; check before publishing. All items below are public documents from standards bodies and framework owners. Confirm the current versions and addresses before linking.

- 1EdTech Consortium: **Open Badges** specification, version 3.0, and its conformance and certification information.
- 1EdTech Consortium: **Comprehensive Learner Record (CLR) Standard**, version 2.0.
- World Wide Web Consortium (W3C): **Verifiable Credentials Data Model**, the base model on which Open Badges 3.0 builds.
- ICoBC: **ICoBC Credentialing Skills Framework (ICSF)**, skill PLAT "Platforms and integration" and the VRITE pillars.
- ICoBC: **ICB-F01 Digital Badges and Credentials Essentials**, the prerequisite course.
- ISO/IEC: **ISO/IEC 27001** on information security management systems, as background for access control and records.

<!-- VERIFY: exact titles, current versions, publication dates and web addresses of all sources above before publishing; no addresses are given here on purpose. -->

Time-sensitive facts in this course: the status of Open Badges 3.0 and CLR 2.0 as current specifications, and the level of platform support and conformance certification. Status as of November 2026; check before publishing.
````
