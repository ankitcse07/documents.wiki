## Introduction
Shell provides user interface to invoke unix commands, internal commands of shell or any executable accessible on file-system. Shell implements job control protocol. Fundamental purpose of an interactive shell is to read commands and create processes to execute the programs specified by the commands 

## Concepts of Job Control
A single command may run single or several processes. For e.g if command is invoked involving pipe(|), then several programs are simultaneously invoked resulting in multiple processes. Even if single program is invoked, it may internally create several child processes. The processes belonging to single command are called process group or job. Every process belong to particular process group. Collection of process groups represents a session. So every new shell represents new session and have associated process groups
