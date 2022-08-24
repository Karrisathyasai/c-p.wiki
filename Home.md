#include<stdio.h>
void main()
{
int i,j,n,k;
clrscr();
printf("enter the value\n");
scanf("%d",&n);
k=n;
for(j=1;j<=k;j++)
{
for(i=1;i<=k;i++)
{
printf("%d\t",i*j);
}
n--;
printf("\n");
}
}