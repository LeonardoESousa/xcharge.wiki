
# Input's Basic Structure
****

Xcharge follows a straightforward input structure, namely

1. Basic Parameters;
2. Initialize the Rates;
3. Choose a Morphology;
4. Set up the lattice's sites energies (HOMO, LUMO, S1... etc);
5. Choose which type of particle will be created.

Regardless of the task in mind, all inputs must have this structure. Comprehensive documentation regarding all those steps is provided in this wiki. In the proceeding topic, we will walk-through a simple example for didactic purposes. This example (and many others) can be found at [here](https://github.com/LeonardoESousa/KMC/tree/main/input_examples).

## Walk-through Example
### Basic Parameters
For simplicity, lets simulate excitons singlets over a crystal. First, we shall set up the basic parameters. Their meaning are self-explanatory.


```python
identifier         = 'singlet'         # output identifier
time_limit         = np.inf            # in ps
animation_mode     = True
save_animation     = False             # if you want to save the animation
animation_exten    = 'gif'             # possible options ('gif' and 'mp4')
marker_type        = 1                 # marker type used at the animation processs ( 0 = balls, 1 = symbols) 
pause              = False             # if you want that the annimation stops in the first frame (debug purposes)
rounds             = 100               # Number of rounds
n_proc             = 1                 # Number of cores to be used
```

### Initialize the Rates
Next, we must initialize the rates involved. In our case, there is only two rates, the Förster transfer rate and the flourescence rate. The Förster rate requires three parameters, namely, the Förster radius (FR), the lifetimes and the transition dipole moments of all materials present. In this example, we will restrict the lattice to have only two types of material (0 and 1). Then, we set FR as

 

```python
r00   = 25   #Forster radius material 0 --> material 0 (Angstrom)    
r01   = 6   #material 0 --> material 1      
r10   = 60       
r11   = 12     
radii = {(0,0):r00, (0,1):r01, (1,0):r10, (1,1):r11}
```

The lifetimes follow similar structure

```python
f0 = 5000    #lifetime of material 0
f1 = 2900    #lifetime of material 1
lifetimes = {0:f0,1:f1}
```

Finally, the Förster rate is initialized by

```python
forster   = Forster(Rf=radii,life=lifetimes,mu=mus)
```
Even simpler, we initiate the fluorescence through

```python
fluorescence     = Fluor(life=lifetimes)
```
Done! We had finished the initialization of the rates. Now, we must add them to the processes dictionaries. Quite generally, Xcharge's inputs will have the following dictionaries:

```python
processes = {'singlet':[], 'triplet':[], 'electron':[],'hole':[]}
monomolecular = {'singlet':[],'triplet':[],'electron':[],'hole':[]}
```
You must fill both according to the rates initialized. Intermolecular rates (such as hoppings, recombinations ... etc) are added on **processes**, while intramolecular are included at **monomolecular**. Therefore, in our case, these dictionaries must be filled as

```python
processes = {'singlet':[forster], 'triplet':[], 'electron':[],'hole':[]}
monomolecular = {'singlet':[fluorescence],'triplet':[],'electron':[],'hole':[]}
```

### Choose a Morphology
Xcharge allows an extensive range of possibilities regarding morphology. Here, we will create a crystal with randomized site's creation. Each lattice's shape has its own parameters. In our case, the morphology.Lattice() object is initialized through four parameters: the number of sites, the unit cell vector, the disorder vector and the composition array. Once each of these parameters is setted, one may simply call the object

```python
num_sites         = 100             #number of sites of the lattice
displacement      = [5, 5, 0]       #vector of the unit cell
disorder          = [0.5,0.5,0.5]   #std deviation from avg position
composition       = [0.5,0.5]       #popuation probility Ex.: distribu_vect[0] is the prob of mat 0 appear in the lattice
lattice_func      = morphology.Lattice(num_sites,displacement,disorder,composition)
```
Further discussion regarding morphology.Lattice() and any other available morphology is provided here.

### Setting up the Energies

### Particle Creation