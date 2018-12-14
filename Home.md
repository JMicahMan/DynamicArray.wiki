| Juan Manzanares |
| :---          	|
| s188041       	|
| Code Design and Data Structure |

## I. Requirements

1. Description of Problem

	- **Name**:Dynamic Array 

	- **Problem Statement**: Make a Dynamic Array
	- **Problem Specifications**: Make it to have an insert, search, sort, and remove function

2. Input Information
- N/A

3. Output Information
- Prints to console for debugging
   
4. User Interface Information
	- N/A

## II. Design

1. _System Architecture_

| 
|:-----------
| 
| 

**DynamicArray**

+DynamicArray()
+~DynamicArray()
+isEmpty()const:bool
+insert(const T&):void
+remove():void
+sort():void
+print():void
+clear():void
+search(const T&):bool

-ArySize:int
-SizeFilled:int
-arry:T*

|
|:------------
|
|

2. _User Interface GIF_

- N/A

1. _Object Information_
 	- Class
    	-  **Name**:DyanmicArray
        	-  Description:the array and the nessesary functions for adding onto and taking from the array
        	- Base Class: N/A
        	- **Attributes**:
            	- Name:ArySize
                	- Description:overall size of the array
                	- Type:int
                	- Range of Acceptable Values:int values

        	- **Attributes**:
            	- Name:SizeFilled
                	- Description:The amont of values currently stored in the array
                	- Type:int
                	- Range of Acceptable Values:int values

            - **Attributes**:
            	- Name:arry
                	- Description:the actual array itself
                	- Type:T*
                	- Range of Acceptable Values:T values



## III Implementation Documentation

**DynicArry.h**
```c++
#pragma once
#include <iostream>

template <class T>
class DynamicArray
{
public:

	DynamicArray();
	~DynamicArray();

	bool isEmpty() const;
	void insert(const T&);
	void remove();
	void sort();
	void print();
	void clear();
	bool search(const T&);

private:

	int ArySize;
	int SizeFilled;
	T* arry;

};

template<typename T>
DynamicArray<T>::DynamicArray()
{
	ArySize = 10;
	arry = new T[ArySize];
	SizeFilled = 0;
	 
}

template<typename T>
bool DynamicArray<T>::isEmpty() const
{
	if (SizeFilled == 0)
	{
		return true;
	}

	else
	{
		return false;
	}
}


template<typename T>
void DynamicArray<T>::insert(const T & other)
{
	if (SizeFilled == 0)
	{
		arry[SizeFilled] = other;
		SizeFilled = SizeFilled + 1;
	}

	else if (SizeFilled > 0 && ArySize > SizeFilled)
	{
		arry[SizeFilled] = other;
		SizeFilled = SizeFilled + 1;
	}
	
	else
	{
		ArySize = ArySize * 2;
		T* temp = new T[ArySize];
		for (int i = 0; i < SizeFilled; i++)
		{
			temp[i] = arry[i];
			
		}

		delete arry;
		arry = temp;

		arry[SizeFilled] = other;
		SizeFilled = SizeFilled + 1;
	}
}

template<typename T>
void DynamicArray<T>::remove()
{
	if (isEmpty() == false)
	{
		SizeFilled = SizeFilled - 1;
	}
}

template<typename T>
void DynamicArray<T>::sort()
{
	for (int i = 0; i < (SizeFilled - 1); i++)
	{
		for (int j = 0; j < (SizeFilled - 1); j++)
		{
			if (arry[j] > arry[j + 1])
			{
				int temp = arry[j];
				arry[j] = arry[j + 1];
				arry[j + 1] = temp;
			}
		}
	}
}

template<class T>
void DynamicArray<T>::print()
{
	for (int i = 0; i < SizeFilled; i++)
	{
		std::cout << (arry[i])<< " ";
	}
}

template<class T>
void DynamicArray<T>::clear()
{
	system("cls");
}

template<class T>
bool DynamicArray<T>::search(const T & other)
{
	for (int i = 0; i < SizeFilled; i++)
	{
		if (arry[i] == other)
		{
			return true;
		}
	}
	return false;
}
```

**main.cpp**
```c++
#include "DynicArry.h"

int main()
{
	DynamicArray<int>* testArray = new DynamicArray<int>();

	//insert adds a value to the array right after the previous value at the end of the array
	// the resualt should be an array with values 5 10 15 4 4 9 4 115 14 35 84 90

	testArray->insert(5);
	testArray->insert(10);
	testArray->insert(15);
	testArray->insert(4);
	testArray->insert(4);
	testArray->insert(9);
	testArray->insert(4);
	testArray->insert(115);
	testArray->insert(14);
	testArray->insert(35);
	testArray->insert(84);
	testArray->insert(90);
	//insert works as intended

	testArray->print();
	// prints the array to console for debugging

	testArray->clear();
	// clears the previously printed array for easier debugging

	// remove should remove the the value at the end of the array
	// the resault should be an array with values 5 10 15 4 4 9 4 115 14 35 84

	testArray->remove();
	// remove works as intended
	testArray->print();
	testArray->clear();

	// sort should sort the array by least to greatest numerical values
	// the resault should be an array with values 4 4 4 5 9 10 14 15 35 84 115
	testArray->sort();
	// sort works as intended
	testArray->print();
	
	// search should find the numerical value in the array that matches the number in the parentheses 
	testArray->search(84);
	// Search works as intended

	
}
```
