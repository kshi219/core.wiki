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


##ToDo
- correct splitter premature exit bug
- study NTS
- integrate with NTS
- Investigate Robustness of peer finding own private endpoint
