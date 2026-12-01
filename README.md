# Linux-IPC-Semaphores
Ex05-Linux IPC-Semaphores

# AIM:
To Write a C program that implements a producer-consumer system with two processes using Semaphores.

# DESIGN STEPS:

### Step 1:

Navigate to any Linux environment installed on the system or installed inside a virtual environment like virtual box/vmware or online linux JSLinux (https://bellard.org/jslinux/vm.html?url=alpine-x86.cfg&mem=192) or docker.

### Step 2:

Write the C Program using Linux Process API - Sempahores

### Step 3:

Execute the C Program for the desired output. 

# PROGRAM:

## Write a C program that implements a producer-consumer system with two processes using Semaphores.
```
/*
 * sem.c - Producer Consumer using System V Semaphores
 */

#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/types.h>
#include <sys/ipc.h>
#include <sys/sem.h>
#include <sys/wait.h>

#define NUM_LOOPS 10

/* Required union for semctl */
union semun {
    int val;
    struct semid_ds *buf;
    unsigned short *array;
};

/* Wait (P operation) */
void wait_semaphore(int semid)
{
    struct sembuf sem_op;

    sem_op.sem_num = 0;
    sem_op.sem_op = -1;
    sem_op.sem_flg = 0;

    semop(semid, &sem_op, 1);
}

/* Signal (V operation) */
void signal_semaphore(int semid)
{
    struct sembuf sem_op;

    sem_op.sem_num = 0;
    sem_op.sem_op = 1;
    sem_op.sem_flg = 0;

    semop(semid, &sem_op, 1);
}

int main()
{
    int semid;
    union semun sem_val;
    pid_t pid;
    int i;

    /* Create semaphore */
    semid = semget(IPC_PRIVATE, 1, 0666 | IPC_CREAT);
    if (semid == -1)
    {
        perror("semget");
        exit(1);
    }

    printf("Semaphore set created, semaphore set id '%d'\n", semid);

    /* Initialize semaphore to 0 */
    sem_val.val = 0;
    semctl(semid, 0, SETVAL, sem_val);

    pid = fork();

    if (pid < 0)
    {
        perror("fork");
        exit(1);
    }

    /* Child Process (Consumer) */
    if (pid == 0)
    {
        for (i = 0; i < NUM_LOOPS; i++)
        {
            wait_semaphore(semid);
            printf("consumer: '%d'\n", i);
            fflush(stdout);
        }
        exit(0);
    }
    else
    {
        /* Parent Process (Producer) */
        for (i = 0; i < NUM_LOOPS; i++)
        {
            printf("producer: '%d'\n", i);
            fflush(stdout);

            signal_semaphore(semid);
            sleep(1);
        }

        wait(NULL);

        /* Remove semaphore */
        semctl(semid, 0, IPC_RMID);
        printf("Semaphore removed\n");
    }

    return 0;
}
```



## OUTPUT
$ ./sem.o 

<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/78753486-c393-497d-b736-c4fe8493985d" />


$ ipcs

<img width="1723" height="270" alt="image" src="https://github.com/user-attachments/assets/85d49b3f-8b9d-40ba-9ee3-5517c091299e" />



# RESULT:
The program is executed successfully.
