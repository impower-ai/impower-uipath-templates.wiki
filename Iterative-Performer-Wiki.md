# Introduction to Iterative Performer 
The Iterative Performer is a speed-focused re-design of the Dynamic Performer. 

# Problems it solves 
- Comes with pre-built Utilities to handle cleaning up QueueItem SpecificContent.
- Has built in utility for parsing paths to Assets/Credentials/Queues 

# Features
- Iterative approach, each instance of a performer will attempt to consume a Queue until it is emtpy. 
- Ability to create multiple folders for different instances of your project. Can create an instance of your process that is ran in Development/Production/Test or whatever else may be reasonable. 
- Will spawn next job when application errors are met, after setting the Transaction Status and cleanly closing the running job. 
- Has dynamic workflows that plug directly into the Main.xaml file, similiar to the Dynamic Performer. These will be mentioned later on. 
- Takes "Should Stop" from Orchestrator into account for working with multiple Queue Items. 
- Can easily be tested with pre-built test case, and ran locally as needed. 
- Built in StopWatch that will calculate the time it took to run a single transaction, and output it directly to the QueueItem. You will see an "ElapsedTime" output, which is the number of seconds it took. In combination with Dynamic Dispatcher, this will show in your output file if applicable. 

# Unique features worth explaining 
## Logging 
For all of the log messages sent out by the performer. There are log fields present. So, in Orchestrator you can click the "I" next to a log for a job and see all the variables set by the performer. This is also transaction specific, so if you see "Transaction complete click for Details", you will see the details of the transaction that just completed. 
## Run Analytics 
At the end of a performers run. You will see a message encapsulated in between "======" logs for the job. These are a quick breakdown for all metrics the performer keeps track of. Such as number of transactions, average time per transaction, total performer run time. 
* You will see this message even if there is an exception. So if an exception occurs, it will print the run analytics before re-throwing your error. Scroll to find it and you will. 

## Exited due to transaction 
This is the message you see when an exception occurs. You can click the "I" next to it and see all the data about the queue item that failed.

## Clean Dictionary
For each QueueItem that is processes by the Transaction.xaml workflow, there is an in argument called CleanDictionary. 
This is a dictionary that has already parsed the QueueItem's SpecificContent into a Dictionary of String, String. So, if you wish to access something from a QueueItem, you can call `CleanDictionary("YourQueueItemKey")` which already returns a string. This saves you from the alternative; `in_TransactionItem.SpecificContent("YourQueueItemKey").ToString()`. 

- The clean dictionary always sets a value that is empty to Nothing, to avoid having to do any null checking

# Iterative Performer Workflows 
For this performer, the logic for each segment of your process is separated from the Main.xaml for ease of us. This means there are three default Workflows the performer will look for the provided in argument folder. 

These are listed in order of execution.

# Performer Workflows breakdown
Note: All workflows must take in the io_ProcessArguments argument. This argument is simply a dictionary of key string, value object that holds values that all of the workflows can access.
Think of this argument as a global variable, whatever you set in there will be usable in all three required workflows. 

## Startup.xaml
The workflow that is called first, at the very start of your process. This typically is where you would call your "Use", or do whatever is required before processing a Queue Item 
### Arguments 
- io_ProcessArguments - Dictionary of arguments.

## Transaction.xaml 
This workflow is called for every queue item. This would be whatever operation you wish to run on each QueueItem. 
### Arguments
- in_CleanDictionary - Cleaned up SpecificContent for the Transaction Item, explained above. 
- in_TransactionItem - QueueItem that is being processes for direct access 
- io_ProcessArguments - Dictionary of arguments 

## Closing.xaml 
This workflow is called at the end of a successful run. Can be used to do whatever you wish. 
### Arguments
- io_ProcessArguments - Dictionary of arguments 

## Kill.xaml 
Workflow called on any exception, this is intended to kill the application at hand for the next bot.
### Arguments
- io_ProcessArguments - Dictionary of arguments

# What is the ProcessArguments dictionary for 
All of the workflows that are ran in the process (Startup, Transaction, Closing), all have access to this dictionary. Think of this, as your in-arguments, and your out arguments. As this in an "in/out" variable for all of the workflows, anything you place in it will be accessible to the other workflows. So if you need to set an "out variable", simply call ProcessArguments("YourOutVariable") = "YourValue". Then, in another workflow you can call ProcessArguments("YourOutVariable"). 


# Flow of the Iterative Performer
1) Parses any arguments provided in the Main.xaml workflow
2) Runs your Startup.xaml in the folder specified in in_ProcessFolder
3) Checks if job should stop in Orchestrator. If yes, Final.xaml called and job stops.
4) Gets transaction item. If no data, Final.xaml called and job stops.
5) Your Transaction.xaml called. Runs process on QueueItem. 
6) Checks if any exceptions occurred in running Transaction.xaml. If yes, throw error and start next job if in_StartNext is True after calling Kill.xaml. 
7) If no error, Set the transaction status and start over and run steps 2-7 again. 
