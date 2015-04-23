## Introduction
Shell provides user interface to invoke unix commands, internal commands of shell or any executable accessible on file-system. Shell implements job control protocol. Fundamental purpose of an interactive shell is to read commands and create processes to execute the programs specified by the commands 

## Concepts of Job Control
A single command may run single or several processes. For e.g if command is invoked involving pipe(|), then several programs are simultaneously invoked resulting in multiple processes. Even if single program is invoked, it may internally create several child processes. The processes belonging to single command are called process group or job. Every process belong to particular process group. Collection of process groups represents a session. So every new shell represents new session and have associated process groups. 

Process group is identified by process group id.  Group id is the pid of the first process in group which also represents the group leader. Every time new command is invoked, processes created due to command becomes the child process of the shell. Direct descendant of shell becomes the group leader and further child process inherits the process group of the parent process(direct descendant of shell). 

A shell that supports job control must decide which process group or job should control the terminal. Otherwise there might be multiple jobs trying to read the terminal and would result in confusion which job should receive the user input. To prevent this shell must cooperate the terminal driver protocol. The tty device driver incorporates the notion of _foreground process group_. The shell gives unlimited access to the terminal to foreground process group. Foreground process group is also sent signals like SIGINT, SIGTSTP, SIGQUIT on keyboard inputs. 

Other process groups running under the shell which don't have access to terminal represents background process group. Any attempt to read/write the terminal by _background process group_ would result in sending signals SIGTTIN/SIGTTOU by terminal driver. 

One can determine foreground process group(tgpid) and process group(gpid) of a process via following ps command

  ps -p <process pid> -o tpgid,gpid


