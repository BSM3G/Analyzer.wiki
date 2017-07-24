# CRTest

The CRTest class is a wrapper for testing whether an event passed certain control region cuts.



## Constructor
```cpp
CRTester(FillVals* _info, string var, double val, string _name);
```
Takes the input values listed and sets the respective 

## Public Functions
bool test(Analyzer* analyzer);
bool partPassBoth(Analyzer*);

## Public Values
const FillVals* info;
const string variable;
const double cutVal;
const string partName;

