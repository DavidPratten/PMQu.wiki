#Quality Checks   
|Check|Theme|Description|Justification|
|---:|:---|:---|:---|"
|1|Resources|Summary with Resource Assignments|Resource Assignments are kept on Activities|
|2|Network|Summary with Successors|Only Milestones and Tasks participate in the Schedule Network.|
|3|Network|Summary with Predecessors|Only Milestones and Tasks participate in the Schedule Network.|
|4|Scheduling|Task with elapsed time > 30 days|It is recommended that tasks have a duration less than the reporting cycle. PMQu assumes a monthly reporting cycle.|
|6|Scheduling|Task with constraint type other than ASAP. Use Deadlines or put constraint on a milestone.|Constraints represent commitments to/from stakeholders or external factors. Model these as Milestones.|
|7|Scheduling|Summary with constraint type other than ASAP|Constraints represent commitments to/from stakeholders or external factors. Model these as Milestones.|
|8|Scheduling|Manually scheduled|Manually scheduled tasks remove the flexibility of the project information to recalculate itself based on updated data. Use milestones to record commitments to/from stakeholders or external factors.|
|9|Resources|Task Type other than Fixed Units|MS Project defaults to Fixed Units. The other modes add little value but do add opportunity for unexpected behaviour of your project information.|
|10|Network|Tasks/Milestones without predecessor|The Schedule Network should be fully connected. The top level Start Milestone is the only Milestone or Task that does not have at least one predecessor.|
|11|Network|Tasks/Milestones without successor|The Schedule Network should be fully connected. The top level Finish Milestone is the only Milestone or Task that does not have at least one successor.|
|12|Scheduling|Tasks without duration specified|Without a duration, the scheduling checks can't proceed.|
|13|WBS|Summary without Start or Finish milestones|To ensure that the WBS and Network are coherent, each summary components is represent in the Schedule Network by a pair of outline children Start and Finish Milestones. The name of the Start Milestone is "Start " followed by the Summary component's name. Likewise, the Finish Milestone's name is "Finish " followed by the Summary component's name.|
|14|Resources|Milestone with Resource Assignments|Milestones have zero duration. Resources are unable to accomplish anything in zero time. If necessary, create a Task for the work of the resource. |
|19|Task Identity|Tasks with Duplicate Names|Use unique non-blank names for tasks so that they can be positively identified.|
|20|Scheduling|Tasks with sub-day duration|Use a more flexible task manager to manage intra day tasks.|
|21|Progress|Tasks with Start date before Status Date with no Actual Start date|This task should already have started.  Enter the Task Actual Start Date or reschedule the task.|
|22|Progress|Tasks with Finish date before Status Date with no Actual Finish date|This task should already have finished. Enter the Task Actual Finish Date or extend the task duration.|
|23|WBS|Start Milestone is not the predecessor of its siblings|Ensure that the Start Milestone is directly or indirectly a predecessor of all its siblings.|
|24|WBS|Finish Milestone is not the successor of its siblings|Ensure that the Finish Milestone I,s directly or indirectly, a successor of all its siblings.|
|25|Progress|Actual Start is after Status Date|The project information appears to predict the future.  Remove the Actual Start date for now.|
|26|Progress|Actual Finish is after Status Date|The project information appears to predict the future.  Remove the Actual Finish date for now.|
|27|WBS|Summary has fewer than two children|A WBS summary component must have at least two child components to be valid.|
|28|Scheduling|Unmet constraint generating negative slack|The combined duration of tasks means that one or more contraints are NOT being met.|
|29|Scheduling|Task has more than 30 days slack|Tasks with more than one reporting cycle worth of slack need further commitments (represented by contrained milestones) to ensure they are completed in a timely fashion.  PMQu assumes a monthly reporting cycle.|
|30|Progress|Milestone %Complete must be 0% or 100%|This is not rocket science.  Milestones have a zero duration.|
|31|Network|Dependency is redundant|The longest path between Tasks will determine the schedule. Dependencies that shortcut the longer path should be removed - they just clutter the schedule.|
|32|WBS|Project has more than one top level task.|The WBS can have only one top level summary component.|
|33|Project|Project Summary Task is visible|MS Project's implementation of the Project Summary Task confuses the cleanness of the WBS structure.  Hide the Project Summary Task.|
|36|Project|Recommend the following settings under File > Options > Schedule| |
|37|Project|You are not using MS Project 2010 or 2013. Your mileage may vary.|Good luck.|
|40|Task Identity|Task has blank name|Use unique non-blank names for tasks so that they can be positively identified.|
|41|WBS|Only this Summary Task's Start Milestone's name may begin with 'Start '|To avoid confusion, use a word like "Begin" instead of "Start" for other milestones.|
|42|WBS|Only this Summary Task's Finish Milestone's name may begin with 'Finish '|To avoid confusion, use a word like "End" instead of "Finish" for other milestones.|
|44|Task Identity|Task with duplicate 'Permanent ID' field|If there is a Custom Number Field called "Permanent ID" defined, its value must be unique.  This message will only appear if you have defined a Custom Number Field called "Permanent ID"|
|46|Network|Tasks with common predecessors suggests that an Interim Milestone is missing|If tasks "C" and "D" both are preceded by tasks "A" and "B" it would be clearer if you added a milestone "E" between them. Milestone "E" is preceded by both "A" and "B" and also, Milestone "E" is succeeded by both "C" and "D". |
|47|Project|Recommend the following settings under Project > Project Information: Schedule From [Project Start Date]|MS Project defaults to scheduling from the Project Start Date. Scheduling from another date adds little value but does add opportunity for unexpected behaviour of your project information.|
|49|Task Identity|Permanent ID field must be 1 or greater|If there is a Custom Number Field called "Permanent ID" defined, its value must be 1 or greater.  This message will only appear if you have defined a Custom Number Field called "Permanent ID"|
|50|Resources|Task is Effort Driven.|MS Project defaults to not Effort Driven. The Effort Driven mode adds little value but does add opportunity for unexpected behaviour of your project information.|
|51|WBS|Start Milestone has a successor which is not a sibling|By definition, a Start Milestone is directly succeeded only by sibling Tasks. |
|52|WBS|Finish Milestone has a predecessor which is not a sibling|By definition, a Finish Milestone is directly preceded only by sibling Tasks. |
|53|Task Identity|Milestone must be zero Duration|This is not rocket science.  Milestones have a zero duration.|

   New tasks created: [Auto Scheduled]  
   Auto scheduled tasks scheduled on: [Project Start Date]  
   Duration is entered in: [Days]  
   Work is entered in: [Hours]  
   Default task type: [Fixed Units]  
   ☐ New tasks are effort driven  
   ☐ Autolink inserted or moved tasks  
   ☐ Split in-progress tasks  
   ☐ Update Manually Scheduled tasks when editing links  
   ☐ Tasks will always honor their constraint dates  
   ☑ Show that scheduled tasks have estimated durations  
   ☑ New scheduled tasks have estimated durations  
   ☐ Keep task on nearest working day when changing to Automatically Scheduled mode  
   ☐ Show task schedule warnings  
   ☐ Show task schedule suggestions|These options simplify the operation of MS Project so that the application is not trying to do too much.
   
 
# FAQ
##How to turn off a quality check
Checks may be excluded for individual tasks by listing the unwanted check numbers, comma separated, in a "Health Check Exclusions" custom Text Column. Checks may be turned off for the whole project by listing the check numbers in this column in the Project Summary Task.  