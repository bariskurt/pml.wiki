## Vector Construction

    Vector v;                   // Empty vector
    
    Vector v(L);                // Vector of length L, initially garbage values
    
    Vector  v({1,3,5,7,9});     // Vector of length 5, with initial 
                                // values 1,3,5,7,9 

    Vector  v(L, data);         // Vector of length L, initialized from 
                                // buffer pointed by double pointer data.

    Vector v(v2);               // Copy constructors 
    Vector v = v2;

## Special Vectors

    Vector v = Vector::Ones(L);   // Vector of length L, all initialized to one.

    Vector v = Vector::Zeros(L);  // Vector of length L, all initialized to zero

    Vector v = Uniform::rand(L);  // Vector of length L, initialized randomly. 
                                  // See Random for more information and other
                                  // available distributions.

## Value Access

    double d = v(i)   // get the i^th element
    v(i) = d+1;       // set the i^th element  

## Algebra

    v = 5;    // sets all elements to given scalar

    v += 5;   // Addition, subtraction, multiplication and
    v -= 5;   // division by a double scalar (in-place)
    v *= 5;
    v /= 5;

    v += v2  // Element-wise addition, subtraction, multiplication 
    v -= v2  // and division of vectors. (in place)
    v *= v2
    v /= v2

    Vector w = v + 5;  // Addition, subtraction, multiplication and
    Vector w = v - 5;  // division by scalar. v is not modified.
    Vector w = v * 5;
    Vector w = v / 5;

    Vector w = v + v2;   // Element-wise addition, subtraction, 
    Vector w = v - v2;   // multiplication and division. v and v2
    Vector w = v * v2;   // are not modified.
    Vector w = v / v2;

    double d = Dot(v1,v2);  // Dot product of two vectors.

## Save / Load / Print

    std::cout << v;         // Prints vector to stream cout.

    v.Save(“filename.txt”)  // Saves vector to text file with precision of 6.

    Vector v2 = Vector::Load(“filename.txt”) // Creates a new vector from file.

## Utilities

    double d = Min(v);              // Minimum element
    double d = Max(v);              // Maximum element
    double d = Sum(v);              // Sum of elements

    v.log();                        // In-place logarithm
    Vector v2 = Log(v);             // Logarithm 

    v.exp();                        // In-place exponentiation
    Vector v2 = Exp(v);             // Exponentiation

    v.psi();                        // In-place DiGamma function
    Vector v2 = Psi(v);             // DiGamma function

    v.normalize();                  // In-place normalization
    Vector v2 = Normalize(v);       // Normalization

    v.normalize_exp();              // In-place normalize-exp
    Vector v2 = Normalize_Exp(v);   // Normalize_Exp
