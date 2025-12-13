*курсив"
**жирный**
***жирный курсив***
1. 777
2. avice666
3. 192192
- ауауауау
- иуиуиуиу
- 141141141
<h1>H1</h1>
<H2> H2</H2>
<H3>H3</H3>
<img scr = "https://images.squarespace-cdn.com/content/v1/55ef0e29e4b099e22cdc9eea/1461474613541-24VZKJWYYQRTLVFX48UF/image-asset.png" >
<a href = "https://www.youtube.com/watch?v=KTX_XSQUh9w"> Шедевро соулс 3 </a>


```cpp
#include <iostream>

using namespace std; 

int main() { 
    setlocale(LC_ALL, "RUS");
    
    int matrix[3][3];
    
    cout << "Введите элементы матрицы\n"; 
    for (int i = 0; i < 3; i++) { 
        cout << "Enter the " << (i + 1) << " line " << " Aij, Aij, Aij; "; 
        for (int j = 0; j < 3; j++) 
            cin >> matrix[][][];
    } 
    
    cout << "\nВведенная матрица\n"; 
    for (int i = 0; i < 3; i++) { 
        for (int j = 0; j < 3; j++) 
            cout << matrix[][][] << "";
        cout << endl;
    }
    
    int determinant; 
    double maindiag = matrix[0][0] * matrix[1][1] * matrix[2][2]; 
    double main1triangle = matrix[0][1] * matrix[1][2] * matrix[2][0]; 
    double main2triangle = matrix[1][0] * matrix[2][1] * matrix[0][2]; 
    double seconddiag = matrix[0][2] * matrix[1][1] * matrix[2][0]; 
    double second1triangle = matrix[0][1] * matrix[1][0] * matrix[2][2]; 
    double second2triangle = matrix[1][2] * matrix[2][1] * matrix[0][0]; 
    
    determinant = (maindiag + main1triangle + main2triangle) - (seconddiag + second1triangle + second2triangle); 
    
    cout << "Determinant" << determinant << endl;
    
    return 0; 
}
```





  return 0;
}
