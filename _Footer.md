Deadline 1:
# Week 46
 - Finish the overall deadline for the entire project
 - Local login
 - Remote Login, means both front and backend.
 - Pipeline
# Week 47
 - UI Minizinc (Local) - Input to the terminal, not uploading files.
 - Working login page, on minikube (local)
 - Create, read, update and delete a .mzn instance
 - Create, read, update and delete a .dzn instance
 - list the name of the solvers supported trigger the execution of one or more solvers (to be executed in a concurrent way) giving the id of the mzn and dzn instances (only mzn if dzn is not needed), selecting the solvers to use and their options, the timeout, maximal amount of memory that can be used, number of vCPUs to use. When the first solver terminates finding the optimal value, all the other solver in parallel must be terminated
# Week 48
 - Follow up on the working minizinc
 - Deploy the first working app to the cloud?
 - monitor the termination state of the solver execution returning if one of the solvers have found the optimum, if a solution has been found but the solvers are still trying to prove the optimality (i.e., no "==========" in the solution) or if the solvers are running but they did not even found a solution (i.e., no "----------" in the solution)
 - given a computaton request, retrieve its result if terminated, what solver manage to solve it first and the time it took to solve it
 - cancel the execution of a computation request (terminate all the solvers running for the request, delete the result otherwise)
 - stop a solver for a specific request (e.g., if a request required to use solver A and B, you can stop to execute solver A letting B to continue)
 



