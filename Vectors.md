    Vector v;                   // Empty vector
    
    Vector v(L);                // Vector of length L, initially garbage values
    
    Vector  v({1,3,5,7,9});     // Vector of length 5, with initial 
                                // values 1,3,5,7,9 

    Vector  v(L, data);         // Vector of length L, initialized from 
                                // buffer pointed by double pointer data.

    Vector v(v2);               // Copy constructors 
    Vector v = v2;

    Vector v = Vector::Ones(L);         // Vector of length L, all 
                                        // initialized to one.

    Vector v = Vector::Zeros(L);        // Vector of length L, all
                                        // initialized to zero                                         
    
    Vector v = Uniform::rand(L);        // Vector of length L, initialized 
                                        // randomly. See Random for other 
                                        // available distributions.