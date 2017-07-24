## Constructor, Destructor, and Getters
```cpp
Analyzer(vector<string> infiles, string outfile, bool setCR = false, string configFolder="PartDet");
```
The constructor takes a set of infiles that will be put into a TChain, and an outfile name that all the output will be recorded in.  As options in the command line, the code allows for Control Regions to be made as well as a different config folder (default is PartDet as seen), and the variables `setCR` and `configFolder` give these options
*****
```cpp
~Analyzer();
```
Standard Destructor
*****
```cpp
void setControlRegions();
vector<int>* getList(CUTS ePos);
double getMet();
double getHT();
double getMHT();
double getMass(const TLorentzVector& Tobj1, const TLorentzVector& Tobj2, string partName);
double getZeta(const TLorentzVector& Tobj1, const TLorentzVector& Tobj2, string partName);
```
All of these setters and getters are used to facilitate the CRTester object which handles all of the control region.  The CRTester object is friends with the Analyzer object, so it can get all of the variables directly (eg instead of getMet(), one can do `analyzer->_Met->pt()`), but this may change in the future to allow for safer usage.  
*****
## Public Functions
```cpp
void clear_values();
```
Function clears all of the necessary vectors and objects to ready for the next event.  Must be called, else not all variables will set correctly
*****
```cpp 
void preprocess(int);
```
Main function of the Analyzer.  This goes through all of the particle and particle combos, applying cuts from the config files to fill the particle arrays with the list of all the respective particles that pass all of the cuts.  All of the preprocess function calls are `getGoodX` to reflect the usage of the preprocess function.
****
```cpp
void fillCuts();
```
Function called after preprocess to go through all of the needed cuts from the `Cuts.in` file and apply the cuts.  The arrays it fills are ones that are used for output, while the `fill_histogram()` function does the same for histograms.
*****
```cpp
void printCuts();
```
Prints out the cutflow table for the end of the run
*****
```cpp
void fill_histogram();
```
Function that fills up the histograms for each event.  Iterates through all FillGroups specified in the `Hist_entries.in` file and sends data to the Histogramer object.  Doesn't do the hardwork though, `fill_folder` does all of the actual filling.
*****

## Private Functions
```cpp
void CRfillCuts();
void fill_Folder(string, const int);

void getInputs();
void setupJob(string);
void initializePileupInfo(string, string);  
void read_info(string);
void setupGeneral(TTree*, string);
void setCutNeeds();

void smearLepton(Lepton&, CUTS, const PartStats&);
void smearJet(const PartStats&);

bool JetMatchesLepton(const Lepton&, const TLorentzVector&, double, CUTS);
TLorentzVector matchLeptonToGen(const TLorentzVector&, const PartStats&, CUTS);
TLorentzVector matchTauToGen(const TLorentzVector&, double);

void getGoodTauNu();  
void getGoodGen(const PartStats&);
void getGoodRecoLeptons(const Lepton&, const CUTS, const CUTS, const PartStats&);
void getGoodRecoJets(CUTS, const PartStats&);
void getGoodRecoFatJets(CUTS, const PartStats&, const string&);

void getGoodLeptonCombos(Lepton&, Lepton&, CUTS,CUTS,CUTS, const PartStats&);
void getGoodDiJets(const PartStats&);
void VBFTopologyCut(const PartStats&);
void TriggerCuts(vector<int>&, const vector<string>&, CUTS);

double calculateLeptonMetMt(const TLorentzVector&);
double diParticleMass(const TLorentzVector&, const TLorentzVector&, string);
bool passDiParticleApprox(const TLorentzVector&, const TLorentzVector&, string);
bool isZdecay(const TLorentzVector&, const Lepton&);

bool isOverlaping(const TLorentzVector&, Lepton&, CUTS, double);
bool passProng(string, int);
bool isInTheCracks(float);
bool passedLooseJetID(int);
bool select_mc_background();

pair<double, double> getPZeta(const TLorentzVector&, const TLorentzVector&);
void create_fillInfo();

inline bool passCutRange(string, double, const PartStats&);  

void updateMet(string syst="orig");
void treatMuons_Met(string syst="orig");
double getPileupWeight(float);
unordered_map<CUTS, vector<int>*, EnumHash> getArray();

double getCRVal(string);
void setupCR(string, double);
```

## Private Values
```cpp
TChain* BOOM;
TTree* BAAM;
TFile* infoFile;
string filespace = "";
double hPU[100];
int version=0;

Generated* _Gen;
Electron* _Electron;
Muon* _Muon;
Taus* _Tau;
Jet* _Jet;
FatJet* _FatJet;
Met* _MET;
Histogramer histo;
Histogramer syst_histo;
Systematics systematics;
JetScaleResolution jetScaleRes;
PartStats genStat;

unordered_map<string, PartStats> distats;
unordered_map<string, FillVals*> fillInfo;
unordered_map<string, double> genMap;
unordered_map<CUTS, vector<int>*, EnumHash>* active_part;
unordered_map<CUTS, vector<int>*, EnumHash> goodParts;
vector<unordered_map<CUTS, vector<int>*, EnumHash>> syst_parts;
unordered_map<CUTS, bool, EnumHash> need_cut;
unordered_map<string,bool> gen_selection;
vector<Particle*> allParticles;
vector<string> syst_names;

static const unordered_map<string, CUTS> cut_num;
static const unordered_map<CUTS, vector<CUTS>, EnumHash> adjList;

vector<int>* trigPlace[nTrigReq];
bool setTrigger = false;
vector<string>* trigName[nTrigReq];
vector<int> cuts_per, cuts_cumul;

double maxIso, minIso;
int leadIndex, maxCut, crbins=1;
bool isData, CalculatePUSystematics, doSystematics;

vector<int>* Trigger_decision = 0;
vector<int>* Trigger_decisionV1 = 0;
vector<string>* Trigger_names = 0;
float nTruePU = 0;
int bestVertices = 0;
double gen_weight = 0;

BTagCalibration calib = BTagCalibration("csvv1", "Pileup/btagging.csv");
BTagCalibrationReader reader = BTagCalibrationReader(BTagEntry::OP_TIGHT, "central");

double rho =20.;

const static vector<CUTS> genCuts;
const static vector<CUTS> jetCuts;
double pu_weight, wgt, backup_wgt;
unordered_map<int, GenFill*> genMaper;

vector<CRTester*> testVec;
int SignalRegion = -1;
bool blinded = true;
clock_t start_time;
std::chrono::time_point<std::chrono::system_clock> start;
```