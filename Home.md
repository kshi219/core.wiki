# Timeline of the GSoC 2016 project: EMS Endpoint Masquerading Set of Rules

## Before and during the coding period:
-Set up programming environment, run a basic team locally

## Week 1
- [X] Further Familiarise with codebase, specifically the overall architecture and how each layer of the protocol is invoked.

## Week 2
- [X] learn about virtual testing strategies using network namespaces and IP tables.

## Week 3
- [X] first creation and basic structure of EMS related classes first based on the simpler DBS instead of NTS ([commits](https://github.com/kshi219/core/commit/25cc2a81ce5682ebb301db65fdd91c4e503d36fb)).

## Week 4
- [X] implement "bare-bones" functionality of EMS protocol...but somehow splitter exits prematurely, no clear error outputs...will debug next week ([commits](https://github.com/kshi219/core/commit/0cf374dd63224697be9101ccb03b57a8f4e45760)).

## Week 5
- [X] debugged premature splitter exit, conducted test using public server, splitter will now properly send out private endpoint of a peer if that peer is behind the same NAT router as the target peer. see ([test_output] https://github.com/kshi219/p2pspTest) folder in test repository for test outputs and description of methodology.
This week's commit: ([commit] https://github.com/kshi219/core/commit/8178a546ac8da698d3dc138d59a462190040c57c)

## Week 6
- [ ] one observed problem is when testing on the remote public server, UDP messages (chunks, hellos) are unable to make it to the recipient, need to investigate causes.



##ToDo
- study NTS
- integrate with NTS
- Investigate Robustness of peer finding own private endpoint
- Please think about if the EMS monitor should have more functionality than the DBS monitor, or not (i.e. if EMS has to add additional functionality to the monitor), and if not, take care that `Monitor_EMS` does not just inherit everything from `Peer_EMS`.
- Test if a peer identifies another peer behind the same NAT correctly towards the splitter. E.g. a chunk got lost, then the receiving peer has to report the sending peer towards the splitter. Make sure (test) that this peer identification is correct (map the local endpoint to the public endpoint, either at the receiving peer itself, or at the splitter).
