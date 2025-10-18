# MSC4371: SCT Conflict Of Interest Resolution

In the current MSC process, MSC authors are encouraged to disclose the context in which the MSC was written. With that,
potential conflicts of interest also get disclosed. Members of the SCT however do not disclose the context of their work
or any potential conflicts of interests in context of reviewing MSCs.

This proposal introduces a conflict of interest policy in the MSC review process for members of the SCT.

## Proposal

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED",  "MAY", and
"OPTIONAL" in this document are to be interpreted as described in RFC 2119.

### Definitions

1. A "conflict of interest" is a situation in which a member of the SCT, for example
    - works for the same company as the author of the MSC.
    - works for a company which has a proprietary offering which would be affected by the MSC. Open source
      implementations are explicitly excluded from this proposal.
2. The "context of a MSC" defines if the MSC has been written either in someones free time or in a work related context.

### Process

1. If a member of the SCT has a conflict of interest due to involvement with certain groups or organizations, they MUST
   declare this publicly.
2. If a MSC gets created which discloses a conflict of interest which overlaps with a conflict of interest of a SCT
   member, their agreement to that proposal MUST NOT be taken into account when beginning the FCP process.

   If this applies to more than 25% of all members of the SCT, they SHOULD review the proposal and their agreement
   SHOULD be taken into account to not stall it. However, all remaining members of the SCT which this section does not
   apply to MUST also agree with the proposal to start the FCP process.
3. People creating proposals SHOULD disclose the context in which the MSC has been written.

## Potential issues

The MSC process can stall if people without a conflict of interest are not reviewing proposals which have a conflict of
interest with more than 25% of the SCT.

## Alternatives

- Making sure that the SCT only consists of less than 25% of members with a shared conflict of interest at any point in
  time—this could mean expanding the SCT for example.
- Not having a process to disclose and deal with conflicts of interest.

## Security considerations

*None which I can think of*

## Unstable prefix

*None*

## Dependencies

*None*

