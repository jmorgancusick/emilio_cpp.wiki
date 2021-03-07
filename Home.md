Welcome to the emilio_cpp wiki!

### Pointers

~~~
#include <iostream>


// Pass by Copy
// ============= stack =============
// a = 5
// =================================
// a = 6
// =================================
//
// =================================

// Pass by Reference
// ============= stack =============
// 0xFF12313233 a = 5         <----- a
// =================================
// 0xFF12313234
// =================================
//
// =================================

void addOneCopy(int a) {
    // a = a + 1;
    a++;
}

// "nice" way of passing pointers
void addOneReference(int& a) {
    // a = a + 1;
    a++;
}

// parameter: address of an integer
// e.g., 0xFF12313233
void addOnePointer(int* a) {
    // a = a + 1;
    // dereference and increment
    (*a)++;
}

// option 1
int addOne(int a) {
    return ++a;
}

// option 2
int addOneOnlyIfPositive(int& a) {

    if (a < 0) { //some error
	return 1;
    }



    return 0;
}

int main() {
    int a = 5;
    std::cout << "Hello World!" << std::endl;
    std::cout << "Int = " << a << std::endl;
    int* memoryAddressOfA = &a; // 0xFF123123123
    addOnePointer(memoryAddressOfA); //addOnePointer(0xFF12321312)
    std::cout << "Int = " << a << std::endl;
    return 0;
}

~~~