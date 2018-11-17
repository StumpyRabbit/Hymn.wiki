Welcome to the Raven wiki!

2-vat test case log dump:

0 [main] INFO club.callistohouse.raven.presentation.AbstractPauwauTest  - 2 Introducers starting
2092 [main] DEBUG club.callistohouse.utils.transport.NIOConversation  - listen: 10001
2108 [main] DEBUG club.callistohouse.utils.transport.NIOConversation  - listening: callisto/127.0.1.1:10001
3208 [main] DEBUG club.callistohouse.utils.transport.NIOConversation  - listen: 10002
3208 [main] DEBUG club.callistohouse.utils.transport.NIOConversation  - listening: callisto/127.0.1.1:10002
3209 [main] INFO club.callistohouse.raven.presentation.AbstractPauwauTest  - 2 Introducers on the air
3505 [first-conversation] DEBUG club.callistohouse.utils.transport.NIOConversation  - x_accept: /127.0.1.1:10001 from /127.0.0.1:52938
Nov 17, 2018 11:46:34 AM com.github.oxo42.stateless4j.StateMachine publicFire
INFO: Firing Calling
Nov 17, 2018 11:46:34 AM com.github.oxo42.stateless4j.StateMachine publicFire
INFO: Firing ExpectProtocolAccepted
3816 [Time-limited test] DEBUG club.callistohouse.raven.core.RavenTerminal  - sending message: DeliverMessage(receiverId: 0 answerId: -1 resolverId: 0 action: lookupSwiss args: [296297781521628139829099877809200071033173557439])
3817 [Time-limited test] DEBUG club.callistohouse.raven.core.RavenTerminal  - sending message: DeliverMessage(receiverId: -1 answerId: -2 resolverId: 0 action: getTheAnswer args: [])
Nov 17, 2018 11:46:34 AM com.github.oxo42.stateless4j.StateMachine publicFire
INFO: Firing Answering
Nov 17, 2018 11:46:34 AM com.github.oxo42.stateless4j.StateMachine publicFire
INFO: Firing ExpectProtocolOffered
Nov 17, 2018 11:46:35 AM com.github.oxo42.stateless4j.StateMachine publicFire
INFO: Firing ReceivedProtocolOffered
Nov 17, 2018 11:46:35 AM com.github.oxo42.stateless4j.StateMachine publicFire
INFO: Firing ExpectIWant
Nov 17, 2018 11:46:35 AM com.github.oxo42.stateless4j.StateMachine publicFire
INFO: Firing ReceivedProtocolAccepted
Nov 17, 2018 11:46:35 AM com.github.oxo42.stateless4j.StateMachine publicFire
INFO: Firing ExpectIAm
Nov 17, 2018 11:46:35 AM com.github.oxo42.stateless4j.StateMachine publicFire
INFO: Firing ReceivedIWant
Nov 17, 2018 11:46:35 AM com.github.oxo42.stateless4j.StateMachine publicFire
INFO: Firing ExpectGiveInfo
Nov 17, 2018 11:46:35 AM com.github.oxo42.stateless4j.StateMachine publicFire
INFO: Firing ReceivedIAm
Nov 17, 2018 11:46:35 AM com.github.oxo42.stateless4j.StateMachine publicFire
INFO: Firing ExpectReplyInfo
Nov 17, 2018 11:46:35 AM com.github.oxo42.stateless4j.StateMachine publicFire
INFO: Firing ReceivedGiveInfo
Nov 17, 2018 11:46:35 AM com.github.oxo42.stateless4j.StateMachine publicFire
INFO: Firing ExpectGo
Nov 17, 2018 11:46:35 AM com.github.oxo42.stateless4j.StateMachine publicFire
INFO: Firing ReceivedReplyInfo
Nov 17, 2018 11:46:39 AM com.github.oxo42.stateless4j.StateMachine publicFire
INFO: Firing ExpectGoToo
Nov 17, 2018 11:46:40 AM com.github.oxo42.stateless4j.StateMachine publicFire
INFO: Firing ReceivedGo
Nov 17, 2018 11:46:40 AM com.github.oxo42.stateless4j.StateMachine publicFire
INFO: Firing Connect
Nov 17, 2018 11:46:40 AM com.github.oxo42.stateless4j.StateMachine publicFire
INFO: Firing ReceivedGoToo
Nov 17, 2018 11:46:40 AM com.github.oxo42.stateless4j.StateMachine publicFire
INFO: Firing Connect
9686 [first-conversation] DEBUG club.callistohouse.raven.core.RavenTerminal  - received message: DeliverMessage(receiverId: 0 answerId: -1 resolverId: 0 action: lookupSwiss args: [296297781521628139829099877809200071033173557439])
9688 [first-conversation] DEBUG club.callistohouse.raven.core.RavenTerminal  - received message: DeliverMessage(receiverId: -1 answerId: -2 resolverId: 0 action: getTheAnswer args: [])
9691 [first-vat] DEBUG club.callistohouse.raven.core.RavenTerminal  - sending message: DeliverOnlyMessage(receiverId: 1 action: value args: [GalaxyObject])
9697 [first-vat] DEBUG club.callistohouse.raven.core.RavenTerminal  - sending message: DeliverOnlyMessage(receiverId: 2 action: value args: [42])
9699 [second-conversation] DEBUG club.callistohouse.raven.core.RavenTerminal  - received message: DeliverOnlyMessage(receiverId: 1 action: value args: [FarRefImpl(hash: 14991145)])
9701 [second-conversation] DEBUG club.callistohouse.raven.core.RavenTerminal  - received message: DeliverOnlyMessage(receiverId: 2 action: value args: [42])
9710 [second-vat] DEBUG club.callistohouse.raven.handlers.RemoteHandler  - GCAnswer
9711 [second-vat] DEBUG club.callistohouse.raven.core.RavenTerminal  - sending message: GCAnswerMessage(answerId: -1)
9715 [second-vat] DEBUG club.callistohouse.raven.handlers.RemoteHandler  - GCAnswer
9717 [first-conversation] DEBUG club.callistohouse.raven.core.RavenTerminal  - received message: GCAnswerMessage(answerId: -1)
9717 [second-vat] DEBUG club.callistohouse.raven.core.RavenTerminal  - sending message: GCAnswerMessage(answerId: -2)
9718 [Time-limited test] INFO club.callistohouse.raven.presentation.AbstractPauwauTest  - The value is: 42
9719 [main] INFO club.callistohouse.raven.presentation.AbstractPauwauTest  - 2 Introducers stopping
9720 [main] INFO club.callistohouse.raven.presentation.AbstractPauwauTest - 2 Introducers off the air