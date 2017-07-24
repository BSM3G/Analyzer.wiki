## Constructor and Destructor
```cpp
Met();
Met(TTree*, string, vector<string>);
virtual ~Met() {}
```
## Public Functions
```cpp
virtual void findExtraCuts() {}
void init();
void unBranch();
double pt() const;
double px() const;
double py() const;
double eta() const;
double phi() const;
double energy() const;
double HT() const;
double MHT() const;
double MHTphi() const;
TLorentzVector p4() const;
TLorentzVector& p4();
void setPtEtaPhiESyst( double, double, double, double, string);
void addPtEtaPhiESyst(double, double, double, double, string);
void addP4Syst(TLorentzVector, string);
void setCurrentP(string);
string getName() {return GenName;};
void update(string);
```
## Public Values
```cpp
TLorentzVector Reco;
TLorentzVector *cur_P;
unordered_map<string, TLorentzVector* > systVec;
unordered_map<string, double > systdeltaMEx;
unordered_map<string, double > systdeltaMEy;
unordered_map<string, double > syst_HT;
unordered_map<string, double > syst_MHT;
unordered_map<string, double > syst_MHTphi;
string activeSystematic;
```
## Protected Values
```cpp
TTree* BOOM;
string GenName;
double mMet[3] = {0, 0, 0};
double MetUnclUp[2] = {0, 0};
double MetUnclDown[2] = {0, 0};
bool hasUncl=false;
```
