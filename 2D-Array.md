include<stdio.h>

void read(int a[10][10],int m,int n);
void sum(int a[10][10],int m,int n);
main()
{
    int a[10][10],m,n;
    printf("enter order of matrix");
    scanf("%d%d",&m,&n);
    if(m!=n)
    {
        printf("invalid order of matrix\n");
        exit(0);
    }
    read(a,m,n);
    sum(a,m,n);
    }
    void sum (int a[10][10],int m,int n)
    {
        int i,j,psum=0,usum=0,lsum=0;
        for(i=0;i<m;i++)
        {
            for(j=0;j<n;j++)
            {
                if(i==j)
                psum=psum+a[i][j];
                else if(i<j)
                    usum=usum+a[i][j];
                else
                    lsum=lsum+a[10][10];
            }
        }
        printf("sum of principle diagonal=%d\n",psum);
        printf("upper triangular sum=%d/n",usum);
        printf("lower triangular sum=%d/n",lsum);
    }
