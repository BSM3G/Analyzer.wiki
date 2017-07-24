## Constructor, Destructor, and Getters
```cpp
Analyzer(vector<string> infiles, string outfile, bool setCR = false, 
         string configFolder="PartDet");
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
double getMass(const TLorentzVector& Tobj1, const TLorentzVector& Tobj2, 
               string partName);
double getZeta(const TLorentzVector& Tobj1, const TLorentzVector& Tobj2, 
               string partName);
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
void preprocess(int event);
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
```
Same as the `fillCuts` function, just made for Control Regions
*****
```cpp
void fill_Folder(string group, const int max, Histogramer& ihisto, int syst);
```
Function that fills the Histogramer object.  The `Hist_entries.in` file is full of different FillGroups which each have respective histograms associated with them.  To keep the Analyzer and Histogramer blind of each other, the Histogramer and fill_Folder function both do not make sure every histogram is filled.  It is on the user to make sure each needed histogram in each FillGroup is present in each if block.  A macro (definition at top of `Analyzer.cc`) is used to make code more compact
*****
```cpp
void initializePileupInfo(string MCHisto, string DataHisto, string DataHistoName, string MCHistoName);  
```
Opens the MC and Data pileup information given in the `Run_info.in` file to create array of pileup weights to be applied if the `CalculatePUSystematics` in the `Run_info.in` file is turned to true.
*****
```cpp
void read_info(string);
```
Helper function that reads in a config file and puts the information into a PartStats object to be used later in the code 
*****
```cpp
void setupGeneral();
```
Helper function for the Constructor.  Initalizes variables not associated directly with a particle such as diparticle info, trigger info, as well as Gen weights.  
*****
```cpp
void setCutNeeds();
```
An abomination of code.  To cut down on time, the code removes particles that aren't utilized in the run (eg, no Electron Cuts or Histograms are in the config files, so the Electron will be skipped).  Future iterations will have this down in a graph-like way (eg Boost::graph library), but for now, the code looks this dreadful.
*****
```cpp
void smearLepton(Lepton& lep, CUTS eGenPos, const PartStats& stats, string syst);
void smearJet(Particle& jet, const CUTS eGenPos, const PartStats& stats, string syst);
```
Both functions set up smearing of the particles for systematics or general smearing.  This is talked about more in depth in the systematics page. 
*****
```cpp
bool JetMatchesLepton(const Lepton&, const TLorentzVector&, double, CUTS);
TLorentzVector matchLeptonToGen(const TLorentzVector&, const PartStats&, CUTS);
TLorentzVector matchTauToGen(const TLorentzVector&, double);
```
These functions do matching related logic.  `JetMatchesLepton` only checks if a jet matches a found lepton within the given `DeltaR` value.  The other two matching functions give more information.  They both look for a Generated particle that matches the given lepton.  If there is a match, the TLorentzVector of the Gen particle is returned.  If none is found, the returned vector is set to the 0 vector.
*****
```cpp
void getGoodTauNu();  
void getGoodGen(const PartStats&);
void getGoodRecoLeptons(const Lepton&, const CUTS, const CUTS, const PartStats&);
void getGoodRecoJets(CUTS, const PartStats&);
void getGoodRecoFatJets(CUTS, const PartStats&, const string&);
void getGoodLeptonCombos(Lepton&, Lepton&, CUTS,CUTS,CUTS, const PartStats&);
void getGoodDiJets(const PartStats&);
void VBFTopologyCut(const PartStats&);
void TriggerCuts(vector<int>&, const vector<string>&, CUTS);
```
These are the main functions called by the preprocess function.  As their names imply, they find the Good (ie pass all the given cuts) particles of a certain type, and then fill up the respective object that lists all of the good particles.  They all follow the same logic of a loop over all given particles, if blocks that test if a given particle passes each cut, and finally a push_back onto the current list of good particles.
*****
```
double calculateLeptonMetMt(const TLorentzVector&);
double diParticleMass(const TLorentzVector&, const TLorentzVector&, string);
bool passDiParticleApprox(const TLorentzVector&, const TLorentzVector&, string);
bool isZdecay(const TLorentzVector&, const Lepton&);
bool isOverlaping(const TLorentzVector&, Lepton&, CUTS, double);
bool passProng(string, int);
bool isInTheCracks(float);
bool passedLooseJetID(int);
pair<double, double> getPZeta(const TLorentzVector&, const TLorentzVector&);
```
Helper functions for all of the `getGoodX` functions.  Their names should be descriptive enough for figure what they do.
*****
```cpp
bool select_mc_background();
```
```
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