A simple use of Jeometry classes. This document is not exhaustive. Please refer to specific pages for more detailled content.

## Creating objects: The Jeometry factory
Jeometry library relies on interfaces for use and builders for instanciation. For the sake of simplicity, all object creation can be done using static methods from the JeometryFactory class (or GeometryFactory class for older version). The following example illustrates how to create basic mathematical objects:
```java
package org.jeometry.sample;

import org.jeometry.factory.JeometryFactory;
import org.jeometry.math.Matrix;
import org.jeometry.math.Quaternion;
import org.jeometry.math.Vector;

/**
 * A first sample program.
 */
public class FirstSample {

  /**
    * The main method.
    * @param args program arguments
    */
    public static void main(String[] args) {
		
      // Create a 3x3 matrix
      Matrix m = JeometryFactory.createMatrix(3, 3);

      // Create a vector of dimension 3
      Vector v = JeometryFactory.createVector(3);

      // Create a quaternion
      Quaternion q = JeometryFactory.createQuaternion();
    }
}
```

## Mathematics
One of the first interest of the Jeometry library is it's mathematical package (org.geometry.math) that provides objects and methods dedicated to computation. The most common objects are Vector, Quaternion and Matrix.

### Matrix
A Jeometry Matrix is the representation of a mathematical matrix, it enables to store real numbers and provide standard computation methods (multiplication, inversion, ...). 

#### Creation
A matrix can be instantiated following different ways:
1. by specifying its dimensions (rows, columns)
2. by initializing with a 2D double array
3. by copying an existing matrix
4. by initializing with a linear double array (using row / column order)

The following sample illustrates all possible ways.
```java
package org.jeometry.sample.math;

import org.jeometry.factory.JeometryFactory;
import org.jeometry.math.Matrix;

/**
 * A matrix creation sample.
 */
public class MatrixCreationSample {

	/**
	 * The main method.
	 * @param args the program arguments
	 */
	public static void main(String[] args) {
	
		// 1. Matrix creation using dimensions.
		Matrix a = JeometryFactory.createMatrix(3, 3);
		
		// 2. Matrix creation using 2D array
		double[][] bdata = new double[][] {{1, 2, 3}, {4, 5, 6}, {7, 8, 9}};
		
		Matrix b = JeometryFactory.createMatrix(bdata);
		
		// 3. Matrix creation by copy 
		Matrix c = JeometryFactory.createMatrix(b);
		
		// 4. Matrix creation using a linear array, row major and column major
		double[] ddata = new double[] {1, 2, 3, 4, 5, 6, 7, 8, 9};
	
		Matrix d = JeometryFactory.createMatrix(3, 3, ddata, Matrix.ROW_MAJOR);
		
		Matrix e = JeometryFactory.createMatrix(3, 3, ddata, Matrix.COLUMN_MAJOR);
	}
}
```
#### Operations
Standard operations on matrices are implemented. Most common operations are:
1. Querying matrix data (dimensions, values)
2. Addition / subtraction
3. Multiplication
4. Transposition / inversion

All operations propose different ways of use. In most of the case, for a specific operation, 3 methods are available:
* A method that return the result as a new object
* A method that set the result within a given pre-instanciated parameter
* A method that modyfy the object itself
