## What will be the output ?

` 

#include <iostream>

const int & get_data()
{const int=15;
return i;
}

int main()
 std::cout<<get_data();

}
'

//Unknown behaviour as we  are returning ref to a local variables.

//Unknown compiler error.. gcc and clang give different or irrelevant error .
