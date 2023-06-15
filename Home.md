#include<iostream>
using namespace std;
int main(){
int a,b;
int c,d;
cout<<"Enter a, b, c and d:"<<endl;
cin>>a;
cin>>b;
cin>>c;
cin>>d;

//Statement : (a>b && c>d)  and (a<b || c<d) 

cout<<"AND operation is:"<<(a>b && c>d)<<endl;
cout<<"OR operation is:"<<(a<b || c<d)<<endl;

return 0;
}
