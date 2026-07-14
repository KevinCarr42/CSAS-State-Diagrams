# CSAS State Flow Diagrams

## Requests

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> UnderApproval: submit
    
    state "Approvals and Recommendations" as Approvals {
        UnderApproval --> AwaitingChanges: reviewer requests changes
        AwaitingChanges --> UnderApproval: changes resubmitted
        UnderApproval --> ReadyForCSASReview: approvals complete
    }
        
    ReadyForCSASReview --> UnderCSASReview: CSAS review created
    
    state "CSAS Review" as CSASReview {
        UnderCSASReview --> ScreenedIn: screen-in request
        UnderCSASReview --> Flagged: return to request lead
        UnderCSASReview --> Rescoping: re-scope
        Rescoping --> UnderCSASReview: updated by request lead
    }
    
    ScreenedIn --> ReferToProcess: process(es) created
    ReferToProcess --> Fulfilled: all non-withdrawn<br>processes completed
    
    state "Draft" as Draft
    state "Under Approval" as UnderApproval
    state "Awaiting Changes" as AwaitingChanges
    state "Ready for CSAS Review" as ReadyForCSASReview
    state "Under CSAS Review" as UnderCSASReview
    state "Screened-in" as ScreenedIn
    state "Flagged" as Flagged
    state "Re-scoping" as Rescoping
    state "Refer to Process" as ReferToProcess
    state "Fulfilled" as Fulfilled
    state "Withdrawn" as Withdrawn
    Fulfilled --> [*]
    Withdrawn --> [*]
        
    note right of Draft
        Submitting requires:
        - all fields are mandatory before submission
        - at least one approver in the approval queue
    end note
    
    note right of Withdrawn
        Can be withdrawn from any state
        except Draft and Fulfilled
    end note
```

## Request Ranking and Scheduling

```mermaid
stateDiagram-v2
    [*] --> Incomplete
    
    Incomplete --> Rating : rated high/medium/low
    Rating --> LeadOffice : update lead office (if required)
    LeadOffice --> Ranking : ranked numerically based on priority
    Ranking --> Scope : regional, multi-regional, or national
    Scope --> SEC : recommend scheduling status to SEC 
    SEC --> SECOff
    SEC --> SECOn
    SEC --> SECTentative
    
    state OFF {
        SECOff --> ADMOff
        ADMOff --> Off
        Off --> Defer
        Defer --> ReviewNextFY
        Off --> Withdraw
    }
    
    state ON {
        SECOn --> ADMOn
        ADMOn --> On
        On --> ReferToProcess : process(es) created
    }
        
    state TENTATIVE {
        SECTentative --> ADMTentative
        ADMTentative --> Tentative
        Tentative --> ReviewThisFY
    }

    state "Incomplete" as Incomplete
    state "Director Priority Rating" as Rating 
    state "Lead CSAS Office" as LeadOffice
    state "RDG/ADM Ranking" as Ranking
    state "Scope" as Scope
    state "Recommendation to SEC" as SEC
    state "SEC recommends Off" as SECOff
    state "SEC recommends On" as SECOn
    state "SEC recommends Tentative" as SECTentative
    state "EOS ADM approves" as ADMOff
    state "EOS ADM approves" as ADMOn
    state "EOS ADM approves" as ADMTentative
    state "Off" as Off
    state "On" as On
    state "Tentative" as Tentative
    state "Refer to Process" as ReferToProcess
    state "review again later this FY" as ReviewThisFY
    state "review again next FY" as ReviewNextFY

    ReferToProcess --> [*]
```

## Processes

```mermaid
stateDiagram-v2
    [*] --> PreToR

    state "Initial status (manual, interchangeable)" as PreToR {
        Initiated --> Tentative
        Tentative --> On
        On --> Deferred
        Deferred --> Initiated

        state "Initiated (default)" as Initiated
        state "Tentative" as Tentative
        state "On" as On
        state "Deferred" as Deferred
    }

    PreToR --> ToRComplete : Terms of Reference posted to website
    ToRComplete --> MeetingComplete : all non-planning meetings completed
    MeetingComplete --> Complete : all non-withdrawn documents completed and posted

    state "ToR Complete" as ToRComplete
    state "Meeting Complete" as MeetingComplete
    state "Complete" as Complete
    state "Withdrawn" as Withdrawn

    Complete --> [*]
    Withdrawn --> [*]

    note right of PreToR
        These states are interchangeable
        and equivalent for app behaviour.
        Used for notekeeping only.
    end note

    note right of Withdrawn
        Can be withdrawn from any state
        except Complete
    end note
```

## TermsOfReference

```mermaid
stateDiagram-v2
    [*] --> Draft

    Draft --> UnderReview : submit for approvals

    UnderReview --> AwaitingChanges : approver requests changes
    AwaitingChanges --> UnderReview : resume review

    UnderReview --> Approved : all reviewers complete

    Approved --> AwaitingTranslation : posting requested<br>& not yet translated

    AwaitingTranslation --> TranslatedAwaitingPosting : translation complete

    TranslatedAwaitingPosting --> Posted : Science Publications post ToR to website

    state "Draft" as Draft
    state "Under Review" as UnderReview
    state "Awaiting Changes" as AwaitingChanges
    state "Approved" as Approved
    state "Awaiting Translation & Posting" as AwaitingTranslation
    state "Translated & Awaiting Posting" as TranslatedAwaitingPosting
    state "Posted" as Posted
    
    note right of Draft
        Submitting requires:
        - upload a document or complete text fields
        - at least one approver in the approval queue
    end note

    Posted --> [*]
```

## Meeting

```mermaid
stateDiagram-v2
    [*] --> NotPosted : meeting created

    NotPosted --> PostingRequested : posting requested
    PostingRequested --> Posted : Science Publications post meeting to website
    Posted --> SoMPSubmitted : SoMP submitted after meeting is completed

    state "Not Posted" as NotPosted
    state "Posting Requested" as PostingRequested
    state "Posted" as Posted
    state "SoMP Submitted" as SoMPSubmitted

    note right of NotPosted
        Posting requires:
        - Not a planning meeting
        - Process has ToR with expected publications
        - Dates are not estimates
    end note

    note right of SoMPSubmitted
        SoMP submission requires:
        - Peer-review meeting (not planning)
        - Meeting has occurred
        - All linked documents confirmed
    end note
```

## Document

```mermaid
stateDiagram-v2
    [*] --> Unconfirmed

    Unconfirmed --> Confirmed : confirm this document
    Confirmed --> ApprovedByChair : chair has approved<br>(should be the first approval)
    ApprovedByChair --> ApprovedByMgmt : director approves<br>(should be the final approval)
    ApprovedByMgmt --> SubmittedToWebPub : sent to Science Publications
    SubmittedToWebPub --> SubmittedToTranslation : sent to translation
    SubmittedToTranslation --> TranslationComplete : translation returned / reviewed
    TranslationComplete --> SubmittedForPub : submitted for publication
    SubmittedForPub --> Posted : Science Publications post document to website

    state "Unconfirmed" as Unconfirmed
    state "Confirmed" as Confirmed
    state "Approved by Chair" as ApprovedByChair
    state "Approved by Science Management" as ApprovedByMgmt
    state "Submitted to Science Publications for Translation" as SubmittedToWebPub
    state "Submitted to Translation" as SubmittedToTranslation
    state "Translation Complete" as TranslationComplete
    state "Submitted for Publication" as SubmittedForPub
    state "Posted" as Posted
    state "Withdrawn" as Withdrawn

    Posted --> [*]
    Withdrawn --> [*]

    note right of Withdrawn
        Can be withdrawn from any confirmed state.
    end note
```

## Document (Science Publications Status)

```mermaid
stateDiagram-v2
    [*] --> Unconfirmed

    Unconfirmed --> Confirmed : confirm this document

    state "Review & Approval" as ReviewApproval {
        Confirmed --> SubmittedByAuthor : submission date set
        SubmittedByAuthor --> UnderReviewChair : sent to chair
        UnderReviewChair --> ApprovedByChair : chair approves
        ApprovedByChair --> UnderReviewCoordinator : sent to coordinator
        UnderReviewCoordinator --> ApprovedByCoordinator : coordinator approves
        ApprovedByCoordinator --> UnderReviewSectionHead : sent to section head
        UnderReviewSectionHead --> ApprovedBySectionHead : section head approves
        ApprovedBySectionHead --> UnderReviewDivMgr : sent to division manager
        UnderReviewDivMgr --> ApprovedByDivMgr : division manager approves
        ApprovedByDivMgr --> UnderReviewDirector : sent to director
        UnderReviewDirector --> ApprovedByDirector : director approves

        state "Confirmed" as Confirmed
        state "Submitted by Author" as SubmittedByAuthor
        state "Under Review - Chair" as UnderReviewChair
        state "Approved by Chair" as ApprovedByChair
        state "Under Review - Coordinator" as UnderReviewCoordinator
        state "Approved by Coordinator" as ApprovedByCoordinator 
        state "Under Review - Section Head" as UnderReviewSectionHead
        state "Approved by Section Head" as ApprovedBySectionHead
        state "Under Review - Division Manager" as UnderReviewDivMgr
        state "Approved by Division Manager" as ApprovedByDivMgr
        state "Under Review - Director" as UnderReviewDirector
        state "Approved by Director" as ApprovedByDirector
    }

    state "Finalization" as Finalization {
        SubmittedToCSAS --> ProofSentToAuthor : proof sent to author
        ProofSentToAuthor --> ProofApproved : author approves proof

        state "Submitted to CSAS Office" as SubmittedToCSAS
        state "Proof Sent to Author" as ProofSentToAuthor
        state "Proof Approved" as ProofApproved
    }

    ApprovedByDirector --> SubmittedToCSAS : submitted to CSAS office

    ProofApproved --> Posted : Science Publications post document to website
    Posted --> PostedUpdated : posting date updated<br>(if necessary)

    state "Unconfirmed" as Unconfirmed
    state "Posted" as Posted
    state "Posted (Updated)" as PostedUpdated
    state "Withdrawn" as Withdrawn

    Posted --> [*]
    PostedUpdated --> [*]
    Withdrawn --> [*]

    note right of Withdrawn
        Can be withdrawn from any confirmed state.
    end note
```

## Document (Translation Status)

```mermaid
stateDiagram-v2
    [*] --> NoTranslation

    NoTranslation --> InProgress : sent to translation
    InProgress --> TranslatedUnreviewed : translation returned
    TranslatedUnreviewed --> TranslatedReviewed : translation reviewed

    state "Translation Not Started" as NoTranslation
    state "Translation In Progress" as InProgress
    state "Translated, Unreviewed" as TranslatedUnreviewed
    state "Translated, Reviewed" as TranslatedReviewed

    TranslatedReviewed --> [*]

```

<br><br><br><br>
