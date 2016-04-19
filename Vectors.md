## Vector Construction
    Vector v;                   // Empty vector
    
    Vector v(L);                // Vector of length L, initially garbage values
    
    Vector  v({1,3,5,7,9});     // Vector of length 5, with initial 
                                // values 1,3,5,7,9 

    Vector  v(L, data);         // Vector of length L, initialized from 
                                // buffer pointed by data.