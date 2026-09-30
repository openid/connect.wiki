# OpenID AB/Connect WG Meeting Notes

- Date: 2026-09-28 23:00 UTC
- Chair: Michael Jones  
- Note taker: Nat Sakimura

## Attendees

- Michael Jones (co-chair)  
- Nat Sakimura (co-chair)  
- Andrii Deinega  
- Brian Campbell (Ping Identity)  
- Gail Hodges (Executive Director, OpenID Foundation)  
- Dima Postnikov (joined late)  
- Val Saidor (Palo Alto Networks; first time attending)

## 1\. Introductions

- Val Saidor (Palo Alto Networks) introduced himself as an identity specialist joining the WG for the first time, looking forward to actively participating and contributing.  
  - Val confirmed IPR coverage; he already participates in other OIDF WGs, including the Shared Signals WG.  
- Michael Jones, Nat Sakimura, Gail Hodges, Andrii Deinega, and Brian Campbell introduced themselves.

## 2\. Code of Conduct, Antitrust Policy, and IPR Agreement reminders

- Michael reminded participants that the Code of Conduct, the Antitrust Policy, and the IPR Agreement apply.  
  - Code of Conduct: [https://openid.net/wp-content/uploads/2025/06/OIDF\_Groups-Activities-Events-Code-of-Conduct-Policy\_Final\_2025-06-12.pdf](https://openid.net/wp-content/uploads/2025/06/OIDF_Groups-Activities-Events-Code-of-Conduct-Policy_Final_2025-06-12.pdf)  
  - Antitrust Policy: [https://www.openid.net/antitrust](https://www.openid.net/antitrust)  
  - IPR Agreement: [https://openid.net/wg/connect/](https://openid.net/wg/connect/)  
- Nat Sakimura volunteered to take notes.

## 3\. Events

1. W3C TPAC, October 26-30, 2026, Dublin  
   - [https://www.w3.org/news-events/tpac/2026/](https://www.w3.org/news-events/tpac/2026/)  
   - The standard registration rate is available until Wednesday.  
2. OpenID Workshop before IIW, Monday, November 2, 2026  
   - The host is one of the new members; Gail believes CrowdStrike is hosting one of the workshops. Wait for the official announcement.  
3. Internet Identity Workshop, November 3-5, 2026, Mountain View  
   - [https://internetidentityworkshop.com/](https://internetidentityworkshop.com/)  
4. IETF 127, November 14-20, 2026, San Francisco  
   - [https://www.ietf.org/meeting/127/](https://www.ietf.org/meeting/127/)  
   - The super early registration rate (saving USD 230\) ended at the same time as this call.  
5. OpenID Conference (the first ever), February 2-4, 2027, London  
   - [https://openid.net/conference/](https://openid.net/conference/)  
   - Call for proposals: [https://openid.net/oidf2027conference\_call-for-proposals/](https://openid.net/oidf2027conference_call-for-proposals/)  
   - Registration is already open.

## 4\. Links to Active Specifications and Repositories

- [https://openid.net/wg/connect/specifications/](https://openid.net/wg/connect/specifications/)  
- [https://openid.net/wg/connect/repositories/](https://openid.net/wg/connect/repositories/)

## 5\. Post-Quantum OpenID Connect

- Tracking issue \#2153, filed by Frederik Krogsdal Jacobsen: [https://github.com/openid/connect/issues/2153](https://github.com/openid/connect/issues/2153)  
  - Comments are welcome there to track things the WG may need to do.  
- Blog post: [https://openid.net/post-quantum-openid-connect/](https://openid.net/post-quantum-openid-connect/)  
  - Can still be tweaked if warranted. Suggested changes go to the Google Doc: [https://docs.google.com/document/d/1tabPqUUMw9CbkJz8AidnBENQ\_vLe1YExyed4lgXO45M/edit?usp=sharing](https://docs.google.com/document/d/1tabPqUUMw9CbkJz8AidnBENQ_vLe1YExyed4lgXO45M/edit?usp=sharing)  
- Brian Campbell's feedback on the blog post:  
  - After finally getting access to the Google Doc, he left a significant number of comments, and it is unclear what is happening with them.  
  - He considered the blog post to be of poor quality and found it problematic that OIDF publishes material like this about the content of WG specifications and the OIDF in general. He asked that the WG reconsider how this is done in the future and that the current post be fixed up in the meantime.  
  - From an outsider's perspective, the feedback mechanisms (an access-restricted document for comments, next to an invitation-only Slack channel that is not visible even to Slack members) create a perception of exclusivity. The difficulty of getting people to do work is not a good reason for that.  
- Gail Hodges recapped the process that led to the blog post:  
  - It started with a more pressing issue raised by Ralph (see note), issue \#2147 on unparseable keys in server JWKS: [https://github.com/openid/connect/issues/2147](https://github.com/openid/connect/issues/2147)  
  - There was a perception that OIDF needed to be proactive and say something. Gail asked the WG for volunteers to write a first cut of the copy; Ethan and Phil (see note) volunteered, and the co-chairs then triaged the feedback.  
  - What was not done was to bring the full copy back to the WG to confirm a WG consensus position. There is no set process for blog posts, and she is open to improvements. Non-technical staff (Serge, Gail) should not be triaging technical comments; the co-chairs need to guide this.  
  - The critical path was getting a warning to implementers that RPs could stop working if implementations did not follow the letter of the spec. The reference to a draft spec that has not been adopted (pointed out by Aaron Parecki and supported by Brian) has already been removed.  
  - Having the document at a private entity's location was 100% an oversight; it should have been in an OIDF community drive, which now exists.  
- Michael Jones:  
  - In the future, anything as consequential as this should be run by the WG for comments early in the review process.  
  - He will review Brian's comments after the call (as an interested party in OpenID Connect rather than as a chair) and make sure Serge, the staff member who worked on the content, knows about them.  
- Moving the Google Doc:  
  - Gail offered to move the document into an OIDF drive and notify the WG.  
  - Michael and Brian were both hesitant to create a second copy at this point because the current URL has been published in the minutes several times. For now, people can request access. Future documents should be created in the OIDF tenant from the start.  
- Slack channels:  
  - Michael asked why the post-quantum and SAML migration Slack channels are private and invitation-only.  
  - Gail said there is no specific reason; since the discussions in WGs are public, the channels should be open. Mike Leszcz or Gail should be able to change the configuration.  
  - (From the chat) Gail tried to change the Slack interest groups to public but does not have the permission to do so. The request is with Mike Leszcz; if the configuration cannot be changed, the interest groups will be re-formed with open permissions to join.  
- Action items:  
  - [ ] \[Michael Jones\] Review Brian Campbell's comments on the post-quantum blog post and make sure Serge is aware of them.  
  - [ ] \[Gail Hodges\] Have the Slack interest-group channels made public (via Mike Leszcz), or re-form them with open join permissions.

## 6\. SAML Transition

- Tracking issue \#2154, also filed by Frederik: [https://github.com/openid/connect/issues/2154](https://github.com/openid/connect/issues/2154)  
- Slack channel \#interest-group-saml-to-oidc-readiness is currently invitation-only; it should be opened up like the other one (see section 5).  
- Karl McGuinness wrote three drafts on this topic: [https://github.com/mcguinness/connect-saml-profiles](https://github.com/mcguinness/connect-saml-profiles)  
  - Including: [https://mcguinness.github.io/connect-saml-profiles/draft-connect-saml-migration-profile.html](https://mcguinness.github.io/connect-saml-profiles/draft-connect-saml-migration-profile.html)  
  - Karl has substantial experience running installations that support both SAML and OpenID Connect.  
  - At some point, the WG will probably be asked whether it wants to use these drafts as part of this work. Michael is not asking that question yet.  
  - Those with SAML and Connect expertise are asked to skim the drafts and give Karl review comments.  
- Andrii Deinega has the drafts in his queue. He has had many customers migrate from SAML to OpenID Connect and helped drive those migrations.  
- Action items:  
  - [ ] \[Andrii Deinega\] Review Karl McGuinness's SAML-to-OIDC profile drafts and send comments.  
  - [ ] \[All\] Those with SAML and Connect expertise: review the drafts and send comments to Karl.

## 7\. OpenID Federation Security Analysis

- The security analysis is underway; the second proposal was accepted a while ago.  
- Vladimir Dzhuvinov (see note) wanted to ask the security researchers whether it would be possible to analyze the Federation policy language.  
  - A discussion call was held on September 18th.  
  - A follow-up call will be held on Tuesday, October 6th. Contact Michael to be added to the invitation.  
- To be clear, this is not being added to the current security analysis. It would be a separate work item if and when the WG decides it is worth doing; this is only a preliminary investigation.

## 8\. OpenID Federation Certification Tests

- GÉANT is funding the development of certification tests for Federation Trust Marks and filed a work item in the conformance suite GitLab: [https://gitlab.com/openid/conformance-suite/-/work\_items/1880](https://gitlab.com/openid/conformance-suite/-/work_items/1880)  
  - Those who care about Trust Mark tests are encouraged to read the work item and the table in it, and to comment on whether these are the right tests.  
- A call is planned for Friday, October 2nd, where Marcus (see note), the lead certification developer for the Federation tests, will talk with the GÉANT researchers who worked on it. Contact Michael to be added to the invitation.  
  - The conformance suite has accepted third-party contributions before, but this should be done mindfully and in a way that works well for everyone.  
- GÉANT has resources to develop more tests in another two months. What should be prioritized?  
  - Tests currently exist for trust chains and statements, but not for some of the other feature groups.  
- Gail Hodges (following the certification team call that morning):  
  - Contributions from GÉANT are warmly welcomed.  
  - She asked Michael, as co-chair representing the WG, to make sure both staff and GÉANT have visibility into what the WG considers requirements, so that the tests developed by Marcus and those developed by GÉANT are complementary, there is a checklist in the end, and the work can be hosted and run by OIDF in due course.  
  - (From the chat) Gail confirmed that the work item was discussed in the certification team call.  
- Dima Postnikov offered to ask around. Several parties are looking at Federation at the moment, and he can do a discovery exercise on which features they are using and what tests would be useful.  
- Gail recalled some stakeholders asking about Trust Marks but could not find the reference.  
- Action items:  
  - [ ] \[Dima Postnikov\] Survey Federation implementers on the features they use and the tests they would find useful, and report back to Michael.  
  - [ ] \[Michael Jones\] Make sure staff and GÉANT have visibility into the WG's requirements for the certification tests.  
  - [ ] \[All\] Review the proposed Trust Mark tests in work item 1880; contact Michael to join the October 2nd call.

## 9\. OpenID Federation Subordinate Events Endpoint

- Implementer's Draft published: [https://openid.net/specs/openid-federation-subordinate-events-1\_0-ID1.html](https://openid.net/specs/openid-federation-subordinate-events-1_0-ID1.html)

## 10\. OpenID Federation Extended Subordinate Listing

- Implementer's Draft published: [https://openid.net/specs/openid-federation-extended-listing-1\_0-ID1.html](https://openid.net/specs/openid-federation-extended-listing-1_0-ID1.html)

## 11\. OpenID Connect Key Binding

- Implementer's Draft published: [https://openid.net/specs/openid-connect-key-binding-1\_0-ID1.html](https://openid.net/specs/openid-connect-key-binding-1_0-ID1.html)  
- Items 9-11: Michael noted that the WG published three Implementer's Drafts in the last month; this has also been announced on the blogs.

## 12\. OpenID Connect Ephemeral Subject Identifier

- The vote for Final status is underway: [https://openid.net/foundation/members/polls/424](https://openid.net/foundation/members/polls/424)  
  - There are now 80 votes; 82 are needed for quorum. The vote closes in two days, and automatic reminders will be sent.  
  - If you have not voted, please do so.  
- Nat Sakimura suggested that the voting system should have a field asking for the reason for an objection.  
  - Michael agreed; this has been discussed before but never implemented. The Infrastructure Committee should probably take it up.  
  - Michael noted that in his first standards work (IEEE, POSIX threads, 1989), a "no" vote was only allowed with actionable comments concrete enough to be applied; if the editors applied them, the "no" was automatically converted to a "yes". You could not vote "no" silently. Nat noted that ISO works similarly. Michael found this useful and suggested OIDF could profitably emulate it, and asked that it be recorded in the minutes.  
- Action items:  
  - [ ] \[All members\] Vote on poll 424 before it closes.  
  - [ ] \[Michael Jones / Nat Sakimura\] Raise with the Infrastructure Committee the idea of a field in the voting system for the reason for a vote, possibly requiring actionable comments with "no" votes.

## 13\. OpenID Federation for Wallet Architectures

- Issues and PRs: [https://github.com/openid/federation-wallet](https://github.com/openid/federation-wallet)  
- At the call on Thursday last week, there were 7 open PRs and 15 open issues. Three PRs with enough approvals, no objections, and sufficient age were merged.  
- Now down to 4 PRs (12 issues per the agenda):  
  - Two have editorial, suggestion-level comments from Francesco Marino of IPZS (see note), Italy, one of the organizations that built both the Italian national ID system and the Italian wallet.  
  - Another has scoping comments.  
- Michael thinks the WG is within a few weeks of being able to make a decision on whether to take this to Implementer's Draft. A number of parties are interested in seeing that happen.  
- Action items:  
  - [ ] \[All\] If you have bandwidth, review the Federation for Wallet Architectures spec.

## 14\. OpenID Connect

- 58 open issues: [https://github.com/openid/connect/issues](https://github.com/openid/connect/issues)  
  - Two new ones are the tracking issues for post-quantum (\#2153) and SAML (\#2154). All the rest date back to the Bitbucket migration and, for various reasons, have not advanced. They were all looked at before, but are uncategorized.  
  - Triage in real time could be done at the end of a call if time allows. Nobody raised a specific issue for discussion this time.

## 15\. OpenID Connect Claims Aggregation

- Issues and PRs: [https://github.com/openid/claims-aggregation](https://github.com/openid/claims-aggregation) (1 PR, 37 issues)  
- Nat Sakimura explained the state of the issues:  
  - Several issues are interrelated, e.g., the unclear positioning of the security assumptions, which potentially impacts various parts of the spec. The work is mostly about writing these out clearly, but because the issues are interconnected, it has to be done carefully, and Nat has not had a dedicated chunk of time for it.  
  - On a previous call, the WG roughly agreed on the security model, but it has not yet been written into the spec. It needs to be written first, followed by the follow-through changes.  
  - Nat is at the SC 27 meeting this week and hopes to work on it next week.  
- Michael noted that now that the spec has been cut down to be very focused, it would be great to get an Implementer's Draft done.  
- Action items:  
  - [ ] \[Nat Sakimura\] Write the agreed security model into the Claims Aggregation spec and work through the interrelated issues.

## 16\. OpenID Connect Native SSO for Mobile Apps

- 6 issues: [https://github.com/openid/native-sso/issues](https://github.com/openid/native-sso/issues)  
- Not discussed; George Fletcher (editor) was not on the call.

## 17\. OpenID Federation Entity Collection

- 5 PRs and 8 issues open: [https://github.com/openid/federation-entity-collection](https://github.com/openid/federation-entity-collection)  
- Not discussed; the work is being driven by European participants who were not on the call.

## 18\. OpenID Connect Enterprise Extensions

- Issues and PRs: [https://github.com/openid/connect-enterprise-extensions/](https://github.com/openid/connect-enterprise-extensions/) (2 PRs, 2 issues)  
- Not discussed; the editors were not on the call.

## 19\. OpenID Provider Commands

- Issues and PRs: [https://github.com/openid/openid-provider-commands](https://github.com/openid/openid-provider-commands) (2 PRs, 3 issues)  
- Not discussed; the editors were not on the call.

## 20\. AOB

### 20.1 OIDF feedback to EMVCo on the Agentic Payments RFC

- Gail Hodges reported that OIDF is consolidating feedback to EMVCo on their Agentic Payments request for comments.  
  - Public feedback was requested via the AIIM Community Group (feedback deadline was last Friday), and the board's Architecture in the Agentic Era committee also provided comments.  
  - OIDF will reply by 9/30 with key themes and some line-item comments. The response will not be positioned as reflecting the views of the OpenID Foundation as a whole, but as an initial response from subject matter experts.  
  - Planned deliverables: (1) a cover letter with key strategic themes, emphasizing the desire for a closer rapport with EMVCo; (2) line-item comments in the format EMVCo requested; (3) a taxonomy of terms, likely a fairly long list.  
  - EMVCo confirmed in a short call last week that they very much welcome OIDF comments, even at this preliminary stage. This is hoped to be the beginning of a more active relationship, enlivening the existing MOU with EMVCo.  
  - EMVCo has an existing relationship with FIDO and W3C on payments (a three-way interest group) that OIDF is currently not part of; there is potential for it to be expanded to include OIDF.  
  - No document is available for review yet. Those with strong interest should contact Gail at [gail@oidf.org](mailto:gail@oidf.org). The number of contributors is being kept manageable ("not too many cooks in the kitchen").  
- Nat Sakimura noted that, for process reasons, the response needs to go to the Liaison Committee mailing list, to make sure that nobody objects to it going out, and the link or document should be shared with all the chairs.  
  - Gail agreed there is value in that, especially as the MOU with EMVCo exists although it has been inactive (no active liaison, which is why this was hard to organize at short notice). She will share the draft with the Liaison Committee for comment.  
  - The timeline is very tight: the main draft must be finished tomorrow after only two hours of triage, and the review period has been two weeks. OIDF may submit by the deadline and then need further discussion to triage the full set of Liaison Committee comments.  
- Nat noted that some terms have different meanings in different communities, and some terms native to EMVCo are not actually defined. He suggested starting to compile a bilateral terminology "conversion dictionary" with EMVCo, which would be very valuable to both organizations' members.  
  - Gail agreed; this is the third deliverable (taxonomy) mentioned above. It might also be valuable to FIDO and W3C.  
  - Nat suggested that they should do their own bilateral ones (EMVCo vs. FIDO, EMVCo vs. W3C). Getting everyone in one room at once would be ideal, but would take long; bilateral dictionaries are more tactical, and they can be combined later.  
- Action items:  
  - [ ] \[Gail Hodges\] Submit the initial OIDF response to EMVCo by 9/30.  
  - [ ] \[Gail Hodges\] Share the EMVCo response draft with the Liaison Committee mailing list (and the chairs) for comment.  
  - [ ] \[All\] Contact [gail@oidf.org](mailto:gail@oidf.org) if strongly interested in contributing to the EMVCo feedback.

### 20.2 Payments landscape committee of the board

- Michael asked about the resolution of the suggestion to form a payments community group or study group, discussed at the board call on Thursday.  
- Gail: The board resolved to start with a committee of the board to look at the payments landscape.  
  - Board members interested in the topic can take part and nominate subject matter experts to contribute to the landscaping exercise.  
  - The committee was not in place before the EMVCo comments were due, so some of these people are being pulled into that effort.  
  - It is seen as a potential precursor to work that could be picked up by WGs, or to a community group with a better-defined scope after due diligence. The committee's duration is on the order of six months, but could be as short as one month if a community group turns out to be better suited.  
  - Interest in payments in the community is rapidly increasing, and OIDF is probably a half step behind SDO peers such as FIDO and EMVCo.  
  - Payments could touch multiple WGs: FAPI (including in relation to services that collect users' login credentials, which the community has worked hard to move away from), Federation, verifiable credentials, and more.

### 20.3 X9

- Gail asked about an open invitation from Robert Gallagher (see note) of Mastercard to present on verifiable credentials to X9, another payments community, and asked for comments on how X9 relates.  
- Nat explained that X9 is the ANSI-accredited community that hosts the ISO/TC 68-related work (open banking, credit cards, payment messaging structures, etc.). OIDF is a member of X9, through which it became a liaison to ISO/TC 68 and TC 68/SC 9\.  
- Gail asked whether TC 68 covers ISO 8583 and ISO 20022\. Nat confirmed they are dealt with in TC 68, and that he believes X9 is the secretariat of TC 68\.

## Closing

- Michael noted that several participants signed up to review documents, which is an important part of the work of the WG.  
- The next call is on Thursday.

## Consolidated Action Items

- [ ] \[Michael Jones\] Review Brian Campbell's comments on the post-quantum blog post and make sure Serge is aware of them.  
- [ ] \[Gail Hodges\] Have the post-quantum and SAML Slack interest-group channels made public (via Mike Leszcz), or re-form them with open join permissions.  
- [ ] \[Andrii Deinega\] Review Karl McGuinness's SAML-to-OIDC profile drafts and send comments.  
- [ ] \[All\] Those with SAML and Connect expertise: review Karl's drafts and send comments.  
- [ ] \[All\] Contact Michael to join the Federation policy language analysis follow-up call on Tuesday, October 6th.  
- [ ] \[Dima Postnikov\] Survey Federation implementers on the features they use and the tests they would find useful, and report back to Michael.  
- [ ] \[Michael Jones\] Make sure staff and GÉANT have visibility into the WG's requirements for the Federation certification tests.  
- [ ] \[All\] Review the proposed Trust Mark tests in conformance suite work item 1880; contact Michael to join the call on Friday, October 2nd.  
- [ ] \[All members\] Vote on the Ephemeral Subject Identifier Final specification poll (poll 424\) before it closes.  
- [ ] \[Michael Jones / Nat Sakimura\] Raise with the Infrastructure Committee a field in the voting system for the reason for a vote, possibly requiring actionable comments with "no" votes.  
- [ ] \[All\] If you have bandwidth, review the Federation for Wallet Architectures spec ahead of a possible Implementer's Draft decision.  
- [ ] \[Nat Sakimura\] Write the agreed security model into the Claims Aggregation spec and work through the interrelated issues.  
- [ ] \[Gail Hodges\] Submit the initial OIDF response to EMVCo on the Agentic Payments RFC by 9/30.  
- [ ] \[Gail Hodges\] Share the EMVCo response draft with the Liaison Committee mailing list and the chairs for comment.  
- [ ] \[All\] Contact [gail@oidf.org](mailto:gail@oidf.org) if strongly interested in contributing to the EMVCo feedback.

## Process Decisions and Proposals

- Consequential blog posts about WG specifications should be run by the WG for comments early in the review process.  
- Working documents such as blog drafts should be created in the OIDF drive/tenant rather than at a private entity's location.  
- Slack interest-group channels related to WG topics should be publicly joinable.