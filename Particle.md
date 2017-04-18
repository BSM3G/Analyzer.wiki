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