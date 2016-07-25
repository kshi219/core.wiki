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
This week's commit: ([commit] (https://github.com/kshi219/core/commit/8178a546ac8da698d3dc138d59a462190040c57c))

## Week 6
- [X] Test + implement if missing: correct peer identification of another peer towards the splitter (splitter gets the target peer's public address. E.g. a chunk got lost, then the receiving peer has to report the sending peer towards the splitter. Make sure (test) that this peer identification is correct (map the local endpoint to the public endpoint, either at the receiving peer itself, or at the splitter).
- [X] investigate possible additional functionality for EMS monitor, perhaps add functionality to allow monitors to be behind NAT routers
- [X] clean up basic implementation of EMS up to this point (remove copied code etc) ([commit] (https://github.com/kshi219/core/commit/13413324c26cdd76ac875c41bde40f1d9a75fbf9))

## Week 7
- [X] one observed problem is when testing on the remote public server, UDP messages (chunks, hellos) are unable to make it to the recipient, debug this problem, as well test Case 2 with monitor at the splitter (POSTPONED FROM WEEK 6)
- [X] prepare for NTS integration, learn the details of how NTS is implemented, try to find methods which may be of use to EMS
- [X] begin NTS integration (to me right now this seems like a very big task mainly due to the complexity of NTS) ([commit] (https://github.com/kshi219/core/commit/f509bc927ebe54d63146e06f9b431172f987e4d7))
- [X] learn how to write test scripts (very little experience in this regard so this may take awhile) for Travis produce some basic scripts that test the functionality implemented in EMS up to this point. As well as NTS tests (if not already covered in existing tests) for existing NTS functionality, the goal is to from here on out be able to write/run tests as each function is developed so as changes are made to more complicated parts of the code base I don't break anything implemented previously.

## Week 8 (some of the ideas here are a bit speculative as I am not yet clear with NTS)
- [X] this will be filled with more detail once I get familiar with NTS in Week 7, in particular from what I know right now problematic bits of NTS functionality for the integration with NTS include port prediction and placing the EMS handshake messages in context with the many NTS messages so there is no inteference/redundancy ([commit] (https://github.com/kshi219/core/commit/f509bc927ebe54d63146e06f9b431172f987e4d7))

## Week 9 
- [X] Finish up NTS integration (I've allocated 2 weeks for this because I think it will be difficult) ([commit] (https://github.com/kshi219/core/commit/dcdefeab87bbb74ed522441056af586be0e3e53e))


## Week 10
- [ ] troubleshoot testing issues involving splitter at IO
- [X] write documentation for everything up to this point, which should be everything needed to do for basic EMS ([commit] (https://github.com/kshi219/core/commit/d087f62d76d6d98bd42491a83df4534e98a8f947))


## Week 11
- [ ] write tests that test existing functionality as well as new combinations of EMS+NTS related scenarios
- [ ] investigate double-NAT scenarios that can be realistically addressed 
- [ ] build local virtual double NAT test networks
- [ ] implement Double-NAT EMS solutions, investigate possible applications to other parts of the protocol
- [ ] produced detailed documentation on work done for double-NAT as this will likely be just a start
- [ ] Identify miscellaneous tasks to further complete for the last 2 weeks, one idea I have is that peers behind the same NAT device are also likely peers that are close in vicinity (in terms of HOPS) and as such should be "close" in terms of their quality of service, place in the stream etc. investigate what possible opportunities for optimization exist in this scenarios for things like handling lost chunks, reporting and kicking free-riding peers that can be handled "locally" instead of via many interactions with the splitter/monitor. Essentially optimising by doing some sort of local clustering where a local set of peers forms its own team by selecting one of their own to act as a sort of "pseudo-splitter" ([briefly described here] (http://www.ual.es/~vruiz/Investigacion/P2PSP/docs/main/WhitePaper/HTML/indexsu26.xht#x48-450007.5)) EMS seems like a good place to break large teams into smaller ones.

## Week 12
- [ ] implement viable miscellaneous ideas after discussing with mentors

## Week 13
- [ ] produce detailed documentation on work done for miscellaneous ideas 
- [ ] final wrap up: clean up code, write any missing tests, edit overall documentation.




##ToDo
- study NTS
- integrate with NTS

