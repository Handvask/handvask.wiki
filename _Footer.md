Deadline 1:
# Week 46
 - Finish the overall deadline for the entire project
 - Local login
 - Remote Login, means both front and backend.
 - Pipeline
 - Meet At the end of the week. Summary of the week for the report
 - README.md for intro to database

# Week 47
 - UI Minizinc (Local) - Input to the terminal, not uploading files.
 - Working login page, on minikube (local)
 - Create, read, update and delete a .mzn instance
 - Create, read, update and delete a .dzn instance
 - list the name of the solvers supported to trigger the execution of one or more solvers (to be executed in a concurrent way) giving the id of the mzn and dzn instances (only mzn if dzn is not needed), selecting the solvers to use and their options, the timeout, maximal amount of memory that can be used, number of vCPUs to use. When the first solver terminates finding the optimal value, all the other solver in parallel must be terminated
 - Summary for the week, what did we do and what are we missing?
# Week 48
 - Follow up on the working minizinc
 - Deploy the first working app to the cloud?
 - monitor the termination state of the solver execution returning if one of the solvers has found the optimum if a solution has been found but the solvers are still trying to prove the optimality (i.e., no "==========" in the solution) or if the solvers are running but they did not even found a solution (i.e., no "----------" in the solution)
 - given a computation request, retrieve its result if terminated, what solver manage to solve it first and the time it took to solve it
 - cancel the execution of a computation request (terminate all the solvers running for the request, delete the result otherwise)
 - stop a solver for a specific request (e.g., if a request required to use of solver A and B, you can stop to execute solver A letting B to continue)
 - Summary for the week, what did we do and what are we missing?
# Week 49
 - monitor and log the platform using a dashboard
 - kill all solver executions started by a user
 - set resources quota to users (e.g., no more than 6 vCPUs in total for user X)
 - delete a user and all his/her data
 - deploy the system and add new computing nodes in an easy way
 - add or remove a solver. It is possible to assume that the solver to add satisfies the submission rules of the MiniZinc challenge (note also that you have to handle the case when a user asks to use a removed solver)
 - Summary for the week, what did we do and what are we missing?
# week 50
 - Working demo that has all the desired feature
 - follow up on what's not working.
 - Go over security and bugs in the system
 - Start slowly on the report, while finishing the code
# Week 51
 - Last touches
 - Good overview of the report.
 - Hand-in the code.


