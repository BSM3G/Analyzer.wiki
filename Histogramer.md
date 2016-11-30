This histogramer is a container for the different root histograms.  It splits the job up to the DataBinner, so if other file format (besides ROOT) are needed, the switch can easily be made by modifying the outfile of the Histogramer and creating a substitute DataBinner class with the functions addVal and fill_histogram ________check this__________________

The Histogramer class works anonymously so histograms to be filled are handled by the DataBinner class.  This means new histograms can be created easily by putting the histogram information into the `PartDet/Hist_info.in` file using the following format
```
<Histogram Name> <# Bins> <Minimum Value> <Maximum Value>

OR FOR 2D Histograms

<Histogram Name> <# Xaxis Bins> <MinX> <Max X> <# Yaxis Bins> <Min Y> <Max Y>
```

Each Histogram must be associate with a FillGroup.  The FillGroup is the header for each section of histograms that starts with the Keyword "Fill".  To facilitate restricting or allowing similar histograms to be written out, the FillGroups have a boolean value that can be flipped to cause the group of histograms to be written out or not.  If one wants a specific histogram to not appear, it can be commented out like the other files (comments follow C and Python style comments of `//` and `#`).  Commenting certain histograms will not speed up the code since the Analyzer will still try to fill all of the Histograms in the FillGroup.  Setting a FillGroup to false on the other hand can cause marginal changes in speed.

## Public Functions
```cpp
  vector<int> get_folders();
  
  unordered_map<string,pair<int,int>>* get_cuts();
  vector<string>* get_order();
  vector<string>* get_groups();
  void setupSVFit(string, string, double, double, double);
  void addVal(double, string, int, string, double);
  void addVal(double, double, string, int, string, double);
  void fill_histogram();
  void setControlRegions();
```
## Private Functions
```cpp
  void read_hist(string);
  void read_cuts(string filename, vector<string>&);
  void fillFolder(string, int, bool, const vector<string>&);
  
  string extractHistname(string, string);
```
## Private Values
```cpp
  TFile * outfile;
  string outname;
  int NFolders;
  int Npdf;
  bool isData
  CR=false;
  unordered_map<string, pair<int,int>> cuts;
  vector<string> cut_order;
  vector<string> folders;
  vector<int> folder_num;
  unordered_map<string, DataBinner*> data;
  vector<string> data_order;
```
  