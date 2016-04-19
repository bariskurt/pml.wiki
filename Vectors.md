
Vector v;
Zero length vector
Vector v(10);
Vector of length 10 with garbage values.
Vector  v(5,  {1,3,5,7,9});
Vector of length 5, with initial values
double data[] = {1,3,5,7,9};
Vector  v(5, data);
Vector of length 5, with initial values
Vector v1;
Vector v2(v1);
Copy constructor
Vector v1;
Vector v2 = v1;
Assignment Operator
Vector v = Vector::Ones(10);
Vector of length 10, all ones
Vector v = Vector::Zeros(10);
Vector of length 10, all zeros
Vector v = Vector::Random(10);
Vector of length 10, values random between [0, 1]
