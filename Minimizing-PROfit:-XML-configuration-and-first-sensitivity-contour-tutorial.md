# Getting started with PROfit: PROconfig the configuration XML # 
Everything that is user definable about the selection/spectra/systematics/binning and physics model is configurable at run time with a single configuration XML. All PROfit executables take the argument `-x  myconfig.xml` or `--xml myconfig.xml`. Here we will describe the basic sections of a configuration xml

## The Mode, Detector, Channel and binning (aka the Bookeeping Section)
```xml
<mode name="nu" />
<detector name="SBND" />
<detector name="ICARUS" />

<channel name="numu" unit="Reconstructed Neutrino Energy [GeV]">
    <bins edges="0.3 0.4 0.45 0.5 0.55 0.6 0.65 0.7 0.75 0.8 0.85 0.9 0.95 1.0 1.25 1.5 2.0 2.5 3.0"/>
    <truebins min="0" max="2" nbins="200"/>
    <subchannel name="cc" plotname="#nu_{#mu} CC" color="#FF6961"/>
    <subchannel name="nc" plotname="#nu_{#mu} NC" color = "#77DD77" />
    <subchannel name="cosmic" plotname="Cosmic" color = "#AEC6CF" />
</channel>

<channel name="nue" unit="Reconstructed Neutrino Energy [GeV]">
    <bins edges="0.0 0.2 0.4 0.8 1.0 1.5 2.0"/>
    <truebins min="0" max="2" nbins="200"/>
    <subchannel name="cc" plotname="#nu_{e} CC" color="#FF7962"/>
    <subchannel name="cosmic" plotname="Cosmic" color = "#77DD90" />
</channel>
```
The above code configures a single mode (`nu`), two detectors (`SBND` and `ICARUS`), each with two channels (`numu` and `nue`). All channels (and the subchannels that make them up) are duplicated exactly for each detector and mode. 

In reality there is no difference between modes and detectors other than human interpretation. Channels are physical observable reco spectra in a variable with a specified reco binning (given by `<bins>`) and true binning (given by `<truebins>`). The classic example is reconstructed neutrino energy for reco variable and `L/E` for true variable for an oscillation fit, but it could be anything. Binning in truth and reco can vary between different channels. 

Each channel is made up of any number of `subchannels` which consist of truth level breakdowns of the prediction, broken down because we want to either (a) Have our model act differently on each subchannel, such as numu's and nue's oscillating differently (b) Apply systematic differently to subchannels. The subchannels are a truth level definition and are not physical, we can't say if an even in data is from a particular subchannel, just the parent channel. When we want to do fits we collapse the subchannels, adding their events into a single channel spectra. By construction each subchannel in a given channel must have the same binning as each other in order to collapse correctly.

In this example we have subchannels such as NC and CC events as well as a cosmic background category. 

The `mode`, `detector`, `channel` and `subchannel` tags must not contains underscores (_) be unique when concatenated together into a single spectra identifier using underscores `mode_detector_channel_subchannel`. This unique identifier is used later to tell PROfit exactly which Monte Carlo events to fill into each spectra. 

At this stage we have not defined what the variable is, or how to fill it from MC, this is just a bookeeping step to define exactly the binning and spectra we want to fill. Filling it is defined later when we get to the MCfile portion. 

## The `model_rule` section (aka defining the physics model)
This section is incomplete but allows for the definition of all physics "rules" that should be applied to any given subchannel defined above. Similar to the channel and subchannel above, this section spells out the bookeeping of the model, but the physics itself is described elsewhere (currently in the `PROmodel.h` class itself.)  

```xml
<model tag="numudis">
    <rule index="0" name="No Osc"/>
    <rule index="1" name="Numu Dis"/>
</model>


<model tag="nueapp">
    <rule index="0" name="No Osc"/>
    <rule index="1" name="Nue App"/>
</model>

<model tag="3+1">
    <rule index="0" name="No Osc"/>
    <rule index="1" name="Numu Dis"/>
    <rule index="2" name="Nue App"/>
    <rule index="3" name="Nue Dis"/>
</model>

```
The above tells us that in the model "3+1" we will have three possible rules, identified by the index's 0,1,2 and correspond to No Osc, NuMU appearance and NuApp. Mode index `0` should always correspond to no-effect and subchannels will default to this if none other are given.

## The `MCfile` section (aka where does our Monte Carlo go?)
This is the most important, but complex XML element. It explains what, where and why in regards the defined subchannels of the analysis. 
Here is a example snapshot of two MCFiles. 

```xml
<MCFile treename="events/selectedNu" filename="my_fake_numufile.root" scale = "1.0" maxevents="50000" pot="1"> 
    <friend treename="events/multisimTree" filename="selmy_fake_numufile.roott"/>
    <friend treename="events/multisigmaTree" filename="my_fake_numufile.root"/>
     <branch
         associated_subchannel = "nu_SBND_numu_cc"
         name                  = "recoE"
         model_rule            = "1"
         true_param_name       = "trueE" 
         true_L_name           = "trueL / 1000"
         pdg_name              = "truePDG"
         incl_systematics      = "true"
         additional_weight     = "CC==1"
         />
</MCFile>

<MCFile treename="events/selectedNu" filename="my_fake_nuefile.root" scale = "1.0" maxevents="50000" pot="1"> 
    <friend treename="events/multisimTree" filename="my_fake_nuefile.root"/>
    <friend treename="events/multisigmaTree" filename="my_fake_nuefile.root"/>
     <branch
         associated_subchannel = "nu_SBND_nue_nc"
         name                  = "recoE"
         model_rule            = "1"
         true_param_name       = "trueE" 
         true_L_name           = "trueL / 1000"
         pdg_name              = "truePDG"
         additional_weight     = "0.3"
         />
</MCFile>
```
The first few attributes give the filename (aka full path to the file) and the treename to load. Now we often have many trees in a file, so the `friend` element allows for friending any umber of TTrees from the same or multiple files. 

The most important aspect is the `branch` tag with the following attributes
* `associated_subchannel` :  This is the subchannel to fill with this file (in mode_detector_channel_subchannel unique tag defined above)
* `name` : Its called name, but this is the actual formula to fill into the subchannel (it can be anything a TTreeFormula can take, so any function of branch names
* `model_rule` : What rule to apply? Use the index defined in `model` above. defaults to 0, i.e no rule.
* `true_param_name` :  The truth formula, again anything a TTreeFormula or TTree->Draw() can use.
* `true_L_name` : Will make this more generic soon in regards any umber of truth variables, hard coded for L: baseline right now. Again a TTreeFormula enabled input.
* `pdg_name` :  Not currently used, oscillated via model rules as described above. 
* `incl_systematics` : Whether this branch should look for systematic variations. This is true by default.
* `additional_weight` : Can be a cut (defined as any TTreeFormula) or scaling to apply event by event. eg `0.5*pot/sin(1+x)` if `pot` and `x` were branches in the TTree or Friended TTree.

## The `variation` section (aka defining systematics!)
Any systematics that are in the allowlist are applied to all MCfiles. You must tell PROfit how to handle each systematic. Currently the options are "covariance" and "spline." In "covariance" mode a covariance matrix will be created using the universes provided for that systematic in the MCFile. This mode assumes the response for that systematic is linear, i.e., a 2 sigma shift would have twice the effect as a 1 sigma shift. In "spline" mode a cubic spline is created using the weights in the MCFile. "Spline" systematics can represent non-linear effects, but at the moment we do not account for correlations between "spline" systematics. "Spline" systematics will also have worse performance than "covariance" systematics, and so one should prefer "covariance" systematics unless there is a reason to expect a non-linear effect.
```xml
<variation_list>
    <allowlist type="covariance">expskin_Flux</allowlist>  
    <allowlist type="spline">GENIEReWeight_SBN_v1_multisigma_ZExpA2CCQE</allowlist>
</variation_list>
```
Can also be configured to use ALL systematics in the file, except ones on denylist. This is MUCH more dangerous, be careful. E.g
```xml
<variation_list>
    <denylist>expskin_Flux</denylist>  
</variation_list>
```

# Making a quick sensitivity contour #
For a first quick example we are going to use the `PROsurf` executable. This is a simple routine to make a NxN grid of numu disappearance chi^2 surface. 

Its arguments are 
```
  -h,--help                   Print this help message and exit
  -x,--xml TEXT               Input PROfit XML config.
  -v,--verbosity ENUM         Verbosity Level [1-4].
  -t,--nthread UINT           Number of threads [Default 1, but recommended to use more!]
  -o,--outfile TEXT           If you want chisq to be dumped to text file, provide name. If filename ends in ".root" will save a TH2 to the root file.
  -g,--grid INT               Set grid size. If one dimension passed, grid assumed to be square, else rectangular
  -s, --stat-only             Make surface without systematics
  --event-by-event            Do you want to weight event-by-event. [Default no]
  -m,--max INT                Max number of events to run over [Default all, Also can be set in XML. Mainly for debugging]
  --logx, --linx              Logarithmic or linear x axis [Default log]
  --logy, --liny              Logarithmic or linear y axis [Default log]
  --xlo, --xhi, --xlims       Set limits for x axis. Can set both using --xlims, or lower and upper individually using --xlo and --xhi [Default xlo = 1e-4 and xhi = 1]
  --ylo, --yhi, --ylims       Set limits for y axis. Can set both using --ylims, or lower and upper individually using --ylo and --yhi [Default xlo = 1e-2 and xhi = 1e2]
  --xlabel, --ylabel          Labels for the x and y axes
  --inject, --inject-systs    Inject signal or systematic shifts to the "data" you are fitting
  --exclude-systs             Use all systematics from the xml except these
  --syst-list                 Override list of systematics from the xml and use only these instead
```
Global verbosity is as follows,  1: Error, 2: Warning, 3 Info, 4 Debug. But at the moment we are a bit loosey goosey applying it strictly. 
So recommended starting example would be 

```
./PROsurf --xml ICARUS_run2_numudis.xml --verbosity 2 --nthread 8 --grid 40 --outfile chisurface_test_v1.csv
 ```
This should take several minutes on a moderate CPU. PROfit is not expected to be the final plotting tool. C++ is poor at this compared to python so while there is some plotting outputs, we mainly expect them to be for quick checks and the "nice" plots will come from matplotlib/python notebooks. The outputs will be as follows
* `PROplot_TTCV.pdf` Simple spectra of the CV prediction
* `PROfit_surface.pdf` Simple 2D histogram plot showing the chi^2 surface
* `chisurface_test_v1.csv` A simple CSV text file with three columns (whitespace seperated)  for log(Sin^22thetamumu), log(Dm^2), chi^2 to be used in plotting routines in python (e.g, the example we provide in `plotting_routines/PROfit_Contour_plotter.ipynb`)

Going forward, once we finalize the HDF5 format for PROfit save/load, this will most likely be included in that rather than a text file.

Then feel free to mix the XML with various differences in systematics and rerun. Bash scripts to run various combinations are currently how I use it, but we are looking to build a more robust set of executable for primary use cases.  