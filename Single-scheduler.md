Version 3 has five schedulers - one for each of Call Synchronisation, Contact Synchronisation, Meeting Synchronisation and Task Synchronisation, and a fifth to handle 'push' tasks. This design is because a great deal of the transducer logic is in the synchronisation classes, which makes them complicated and heavyweight.

I believe this is a conflation of concerns - scheduling and transduction are separate, and, indeed, transduction Outlook => CRM is different from transduction CRM => Outlook.

In version 4 there will be exactly one scheduler. It will probably be based on the [System.Threading.Tasks.TaskScheduler](https://msdn.microsoft.com/library/system.threading.tasks.taskscheduler.aspx) class.