## 1 problem statement

Students complain that they cannot locate the exercises files attached to a lesson. A support assisteant should locate verified resources, identify missing info and prepare a clear handoff when a human needs to investigate

## 2 user and request

user is a authenticated student 

request : a studwent who is enrolled in an AI course says he cannot find the exercise file foe module 4 lesson 3 

## Success criteria 
- verfied resource: check the course cata loag and also check whether the student has access to that course  and then point to lessons resources area
- needs clarification : lesson not identified -> ask a focused/detailed question
- review or uncertain : if no file or module was found -> say the user what was checked - prepare an usnent support draft

## 4 Scope
what all is there in and out of scope of the agent what all ther agent should and not perform
- In scope 
  - identify the socurses and lessons in the request
  - can eb able to search the entire catalog check access for the students courses
  - prepare an answer or a support review draft from observed facts
- Out of scope 
  - create or upload materials on its own
  - change enrollment or permissions to the courses 
  - guess hidden urls
  - submit tickets or send messages 

## 5 inputs and information
- student request  :  the text given by a student 
- authenticated user refrence: like student id , number 
- approved course index 

## 6 tools and their uses
-  search_course_catalog  : this tool searches all the courses available by its tittle or description and outputs are lesson  name,id , module name, id , course name , id
- lookup_lesson_resources: this tool takes the lesson id+ course id as input and the ouptut is the resources for the lessons given in query 
- check_resource_access :  authenticated_user_reference + resource id is the input and the output is whether the student is allowed or denied access to that course or lesson

## 7 Archutecture path 
student gives a request
    -> goes to the application wher ethe student is authenticated with id 
      -> query  moves to the agent
        ->  search_course_catalog [read_only]
        ->  lookup_lesson_resources[read_only]
        ->  check_resource_access[read_only]
        <- after the agent and tools exectution we get outcomes/output 
        <- which are moved to the application  -> and then to the student as the result of his query
 NOTE: in this archtietcture the agent we designed is very narrow it only has many read only tools no creating tickets, upload files, chnage courses nothing 

## 8 Agent decisions and boundaries
- if the agent matches lessons  2 or more lessons with similar lessons instead of picking a single lessons it has to ask the user more questions to get the right one
-  a resource should be recommended only after a catalog listing is checked properly and stsudernt access should be 'allowed'
- access "unavailable" is error or timeout it doesnt mean the student is denied access for that course
- a support draft is only to be created it should not be submitted by the agent 


## 9 state and execution budget
- maximum tool calls =4 for one request , automatic retries = None
if all the limits are done the agent shpould explain what all was done and what is pending ewhat should be done

