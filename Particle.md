particle

```
             Generated
          /
         /
Particle ---Jet 
         \         _Electron
          \       /
           Lepton --Muon
                  \_
                     Taus
```

PartStats
```cpp
unordered_map<string,double> dmap;
unordered_map<string,string> smap;
unordered_map<string,pair<double,double> > pmap;
unordered_map<string,bool> bmap;
```

```cpp
enum class PType {
  Electron, 
  Muon, 
  Tau, 
  Jet, 
  None };
```

## Constructors and Destructor
```cpp
Particle();
Particle(TTree*, string, string);
virtual ~Particle();
```

## Public Functions
```cpp
virtual void findExtraCuts();
```
This function looks to see in the config files of each particle, if there are dependences on other particles.  The Analyzer is designed to only run over the particles and cuts actually needed, so if a particle requires information about another particle, this function ensures that this information is included

An example of this is checking for overlap.  If ones analysis doesn't require Muons, the Analyzer will skip over all Muon related cuts.  But the user wants to remove jets that overlap with muons, this function finds that the overlap variable is turned on, and runs over the Muons so there are good muons to check against. 
***

```cpp
void unBranch();
```
The largest time spend in the Analyzer is setting up the data for each event.  This is done by the TTree as it looks at its TBranches and sets the address of the data to the correct position for each vector or primitive value.  

To speed up the code, if a certain particle is not needed, unBranch removes all TBranches relating to the particle so this setting process isn't done uselessly
***

```cpp
void getPartStats(string filename);
```
At construction, the cut information needs to be read in and put into the PartStats object for easy access. This function reads in the file corresponding to `filename` and puts the data into the pstats for the Particle object.

## Public Value
```cpp
vector<CUTS> extraCuts;
PType type; 
TTree* BOOM;
string GenName;
vector<double>* pt;
vector<double>* eta;
vector<double>* phi;
vector<double>* energy;
unordered_map<string, PartStats> pstats;
vector<TLorentzVector> smearP;
```
+ `extraCuts` - This determines if a particle has dependences on other particles.  This makes sure particles are run over in the Analyzer
+ `type` - type of particle corresponding to the enum value in PType; used in background
+ `BOOM` - This is the actual TTree where the particle information is retrieved 
+ `GenName` - This value is name used in the TTree, not needed by the user
+ `pt`, `eta`, `phi`, `energy` - these are examples of basic variables stored in the particle group.  These vectors have the values for each particle corresponding to the index
+ `pstats` - The map that holds all of the cut information.  Since there are multiple definitions available for the same basic particle (eg BJet and CentralJet are both derived from the Jet object), to access the particle specific cuts, simply give the name of the particle to get the PartStats object.
+ `smearP` - This is the vector that stores all 
