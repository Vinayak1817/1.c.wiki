#include<stdio.h>
#include<stdlib.h>
#include<string.h>
typedef struct Node{
    int data;
    char name[30];
    struct Node *next;
    struct Node *prev;
}*node;
node createNode(){
    node temp;
    temp=(node)malloc(sizeof(struct Node));
    printf("enter the data\n");
    scanf("%d",&temp->data);
    printf("enter the name\n");
    scanf("%s",temp->name);
    temp->next=NULL;
    temp->prev=NULL;
    return temp;
}


node insertRear(node head){
    node New=createNode();
    New->next=NULL;
    New->prev=NULL;
    if(head==NULL)
        return New;
      node  cur=head;
        while(cur->next!=NULL){
                cur=cur->next;
         }
         cur->next=New;
    New->prev=cur;
    return head;
}
node insert(node head){
    node New=createNode();
    New->next=NULL;
    New->prev=NULL;
    if(head==NULL)
        return New;
      node  cur=head;
        printf("Enter the name\n");
        char t[30];
        scanf("%s",t);
        while(cur->next!=NULL){
                if(strcmp(t,cur->name)==0){
                        node temp;
                temp=cur->next;
                    cur->next=New;
                    New->next=temp;
                    break;
                }
                cur=cur->next;
         }

         cur->next=New;
    New->prev=cur;

    return head;
}
node del(node head){
      node  cur=head,prev=NULL;
        char t[30];
        printf("Enter the name\n");
        scanf("%s",t);
        int count=0;
        while(cur!=NULL){
            count++;
                if(strcmp(t,cur->name)==0){
                      if(count==1){
                        head=cur->next;
                        return head;
                      } else{
                          node temp=cur->next;
                          prev->next=temp;
                         return head;

                      }

                }
                prev=cur;
                cur=cur->next;
         }

}
void display(node head){
    node cur=head;
    while(cur!=NULL){
    printf("%d  %s\n",cur->data,cur->name);
    cur=cur->next;
    }
}
int main(){
      node head=NULL;
    int num;

    for(;;){
    printf("\n1)insertRear 2)display 3)insert 4)delete\n");
    scanf("%d",&num);
    switch(num){
    case 1:
        head=insertRear(head);
        break;

    case 2:
        display(head);
        break;

    case 3:
       head=insert(head);
        break;

    case 4:
       head=del(head);
        break;

    }
    }

}
