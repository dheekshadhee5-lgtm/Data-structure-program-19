# Data-structure-program-19
#include<stdio.h>
Struct job
{
 Int id;
 Int priority;
};
Struct job q[10];
Int n=0;
Void insert(int id,int pr)
{
 Int i=n-1;
 While(i>=0 && 
q[i].priority>pr)
 {
 Q[i+1]=q[i];
 i--;
 }
 Q[i+1].id=id;
 Q[i+1].priority=pr;
 N++;
}
Void display()
{
 Int I;
 Printf(“Print Queue:\n”);
 For(i=0;i<n;i++)
 Printf(“Job %d Priority 
%d\n”,q[i].id,q[i].priority);
}
Int main()
{
 Insert(1,2);
 Insert(2,1);
 Insert(3,3);
 Display();
 Return 0;
 Print Queue:
Job 2 Priority 1
Job 1 Priority 2
Job 3 Priority 3
