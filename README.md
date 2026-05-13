#include<iostream>
using namespace std;
class Student{
    int marks;
    public:
    Student(int m){
        marks = m;
    }
    //Overloading ++ operator
    void operator++(){
        marks++;
    }
    void display(){
        cout<<"Marks:"<<marks<<endl;
    }
};
int main(){
    Student s(50);
    ++s;//Calls overloaded operator
    s.display();
    return 0;
}
