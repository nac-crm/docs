# What is inside the bridge

This is the planned design of nac. Nothing here is built, and any of it may change. Each part has a plain name from our stories, and a technical name for engineers.

![Five walls standing one behind another on a bridge: front door, helpers, waiting room, strongroom and reading room.](pictures/layers.png)

## The five parts

| Plain name | What it does | Technical name we have in mind |
|---|---|---|
| **Front door** | Asks short, clear questions. Scans files. Keeps one copy if a request is sent twice. Gives a case number | Accessible web form, malware scan, idempotency key |
| **Helpers** | Check who is asking, and send messages | Sign-in service, email or text service |
| **Waiting room** | Checks that nothing is missing, then holds requests safely when it is busy or the record is closed for an update | Validation, message queue, automatic retry |
| **Strongroom** | Keeps the record: owner, clock, private details and logbook | Microsoft Dataverse, role-based access, audit trail |
| **Reading room** | Lets leaders see patterns without seeing names | Read-only reports from a copy |

They are separate so that a problem or a change in one does not bring down the rest. A small organisation may not need every part.

## How a request is wrapped

The request itself stays as the person wrote it. Five things are added around it:

1. **An address label:** who it is from, and a case number.
2. **An owner's band:** one named person, and a cover.
3. **A clock:** it counts the days that matter in that organisation. It can also count back from a date that can't move, or count days of silence.
4. **A lock:** who may open it. Private details stay covered until someone with the right role gives a reason.
5. **A logbook:** each change and each look, with the name and the time.

## Choices we have made

- **One owner, not a team.** When everybody owns a request, nobody does.
- **What, not why.** People see what they have to do. Only those who need the private reason can open it.
- **Nothing is thrown away.** If a request can't be handled automatically, a person looks at it.
- **Someone at risk is never left in a queue.** A person is told straight away.
- **Parts can be swapped.** For example, councils and state-funded schools [can use GOV.UK Notify](https://notifications.service.gov.uk/features/who-can-use-notify) to send messages, but charities and universities can't. They would use another service in the same place.
- **The records belong to the organisation.** It can take them all away at any time.

## Built on what?

We plan to build first on Microsoft's platform, because many organisations of this size already use Microsoft 365. An open-source version is a later possibility, not a promise.
