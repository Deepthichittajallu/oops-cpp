# 📘 OOPS Complete Interview Guide (C++)

---

## 🧱 Class and Object

**Definition:**
A class is a user-defined data type that groups data members and member functions into a single unit. It acts as a blueprint for creating objects.

An object is an instance of a class used to access its members.

**Example:**
```cpp
class Student {
public:
    string name;
    void display() {
        cout << name;
    }
};
```

---

## 🔐 Encapsulation

**Definition:**
Encapsulation is the process of binding data and functions together and restricting direct access using access modifiers.

**Example:**
```cpp
class Account {
private:
    double balance;
public:
    void setBalance(double b) {
        if(b >= 0) balance = b;
    }
    double getBalance() {
        return balance;
    }
};
```

---

## 🎭 Polymorphism

**Definition:**
Polymorphism means one name, many forms.

### Compile-time
```cpp
class Add {
public:
    int add(int a,int b){ return a+b; }
    double add(double a,double b){ return a+b; }
};
```

### Runtime
```cpp
class Animal {
public:
    virtual void sound(){ cout<<"Animal"; }
};

class Dog : public Animal {
public:
    void sound(){ cout<<"Dog"; }
};
```

---

## 🧬 Inheritance

**Definition:**
Derived class acquires properties of base class.

```cpp
class A {
public:
    void showA(){ cout<<"A"; }
};

class B : public A {
public:
    void showB(){ cout<<"B"; }
};
```

---

## 🎯 Abstraction

**Definition:**
Hiding implementation details.

```cpp
class Shape {
public:
    virtual void draw() = 0;
};

class Circle : public Shape {
public:
    void draw(){ cout<<"Circle"; }
};
```

---

## 👥 Friend Class

```cpp
class B;

class A {
private:
    int x = 10;
    friend class B;
};

class B {
public:
    void show(A a){
        cout<<a.x;
    }
};
```

---

## 🏗️ Constructors

```cpp
class Student {
public:
    string name;
    Student(){ name="Unknown"; }
    Student(string n){ name=n; }
};
```

---

## 💣 Destructor

```cpp
class Demo {
public:
    ~Demo(){
        cout<<"Destroyed";
    }
};
```

---

## 🔁 This Pointer

```cpp
class A {
public:
    int x;
    void setX(int x){
        this->x = x;
    }
};
```

---

## ⚡ Static

```cpp
class A {
public:
    static int count;
};
int A::count = 0;
```

---

## 🚀 Final Tip

Encapsulation → Control  
Inheritance → Reuse  
Polymorphism → Flexibility  
Abstraction → Simplicity  
