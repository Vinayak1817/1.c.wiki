#include<stdio.h>
#include<stdlib.h>
#define SIZE 10

 struct stack
{
   int top;
   int num[SIZE];
};

 void push( struct stack *sp,int num);
 int pop(struct stack *sp);
 void reverse(struct stack *sp,int num);

 int  main()
 {
  int num;
  struct stack sp;
  sp.top=-1;
  scanf("%d",&num);
  reverse(&sp,num);
  return 0;
   }


void push(struct stack *sp,int num)
 {
   if(sp->top==SIZE-1)
       printf("STACK OVERFLOW\n");
   else
    {
       sp->top++;
       sp->num[sp->top]=num;
   }
 }


 int pop(struct stack *sp)
 {
     int num;
     if(sp->top==1)
         printf("STACK UNDERFLOW\n");
     else
     {
         num=sp->num[sp->top];
         sp->top--;
     }
     return num;
 }
void reverse(struct stack *sp,int num)
{
    int m,rem,factor=1,rev=0;



}