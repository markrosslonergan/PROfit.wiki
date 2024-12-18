The PROsurf executable creates a chi2 surface and save the result to be used by an external plotting tool.

# PROsurf Options

The complete list of options for PROsurf can be printed using the usual `-h, --help` options. The output of this is shown below.

```
Usage: build/bin/PROsurf [OPTIONS]

Options:
  -h,--help                   Print this help message and exit
  -x,--xml TEXT REQUIRED      Input PROfit XML config.
  -m,--max INT [50000]        Max number of events to run over.
  -v,--verbosity ENUM [1]     Verbosity Level [1-4].
  -t,--nthread UINT [1]       Number of fits.
  -o,--outfile TEXT           If you want chisq to be dumped to text file, provide name
  -g,--grid INT [40]          Set grid size. If one dimension passed, grid assumed to be square, else rectangular
  --xlims [FLOAT,FLOAT] Excludes: --xlo --xhi
                              Limits for x-axis
  --ylims [FLOAT,FLOAT] Excludes: --ylo --yhi
                              Limits for y-axis
  --xlo FLOAT [0.0001]  Excludes: --xlims
                              Lower limit for x-axis
  --xhi FLOAT [1]  Excludes: --xlims
                              Upper limit for x-axis
  --ylo FLOAT [0.01]  Excludes: --ylims
                              Lower limit for y-axis
  --yhi FLOAT [100]  Excludes: --ylims
                              Upper limit for y-axis
  --xlabel TEXT [sin^{2}2#theta_{#mu#mu}]
                              X-axis label
  --ylabel TEXT [#Deltam^{2}_{41}]
                              Y-axis label
  --inject [FLOAT,FLOAT] [0 0]
                              Physics parameters to inject as true signal.
  --inject-systs [TEXT,FLOAT] ...
                              Systematic shifts to inject. Map of name and shift value in sigmas. Only spline systs are supported right now.
  --syst-list TEXT ... Excludes: --exclude-systs
                              Override list of systematics to use (note: all systs must be in the xml).
  --exclude-systs TEXT ... Excludes: --syst-list
                              List of systematics to exclude.
  --event-by-event            Do you want to weight event-by-event?
  -s,--statonly               Run a stats only surface instead of fitting systematics
  --logx,--linx{false}        Specify if x-axis is logarithmic or linear (default log)
  --logy,--liny{false}        Specify if y-axis is logarithmic or linear (default log)
```

## Basic Options

The only required parameter to PROsurf is `-x, --xml` which tells PROsurf which xml config to use for the fit. The xml contains information like input files, binnings, systematics to use, and which oscillation models to use for each channel/subchannel. More information can be found in the [tutorial](https://github.com/markrosslonergan/Elephant_Vanishes/wiki/Minimizing-PROfit:-XML-configuration-and-first-sensitivity-contour-tutorial).

The `-m, --max` option can be used to restrict the number of events used in the fit. By default all events in the input file specified in the xml are included in the fit, but there is the option to restrict it to only a subset of the available events.

The `-v, --verbosity` option set the verbosity of logging. The valid options for this are the integers 1, 2, 3, 4 in increasing verbosity. Verbosity 1 will print only error messages, 2 will print warning as well, and 3 will print useful information users may be interested in. Verbosity 4 is for debugging.

## Fit Options

The `-o, --outfile` option specifies where to save the surface. If a filename ending in ".root" is provided a TH2D called "surf" will be saved to the specified file. If any other name is provided a text file with that name will be created saving the points in the grid and the chi2 value for that grid point as text. This is intended to be used with the plotting script in `plotting_routines/`. In the future we may allow filled surfaces to be saved to HDF5 files as well.

The `-g, --grid` option controls the number of grid points PROsurf will scan over to make the chi2 surface. The default grid is 40x40. If a single value is given, a square grid is created with each side having the number of bins specified. If two values are given, a rectangular grid is created where the first value specifies the number of bins on the x axis and the second value specifies the number of bins on the y axis.

PROsurf allows for fits the be spread out across multiple threads. `-t, --nthread` specifies the number of threads to be used. The surface will then be spread out across these threads.

The `-s, --statonly` option will exclude systematics from the fit and calculate a chi2 using statistical uncertainty only.

The `--xlabel` and `--ylabel` options will add labels to the x and y axes respectively.

The `--xlims`, `--xlo`, and `--xhi` options control the limits of the x axis. The default values are 0.0001 for xlo and 1.0 for xhi. Either xlo or xhi can be specified alone, and this will change only the value desired and not the other. If `--xlims` is used both values must be specified. `--xlims` excludes the ability to use `--xlo` or `--xhi`. `--ylims`, `--ylo`, and `--yhi` have the same behavior for the y axis. `--xlims` does not exclude the usage of `--ylo,--yhi` and similarly `--ylims` does not exclude the usage of `--xlo,--xhi`.

The default space we scan over has log axes on both x and y. This can be controlled using the `--logx, --linx` and `--logy, --liny` options where `--linx` and `--liny` makes the x and y axes linear respectively. WARNING: The fitter currently expects dm^2 and sinsq2t to both be log right now.

## Addtional Options

By default PROsurf will use the true L/E bins defined in the xml to calculate oscillations. This provides a significant performance improvement over calculating an oscillation probability for each event individually. The flag `--event-by-event` will make PROsurf calculate oscillation probabilities for each event instead of using the true L/E bins. In principle, this is more accurate than binning in true L/E, but in practice, the difference is small for >100 true L/E bins.

The expected usage of PROfit is to use all the systematics listed in the `allowlist` of the xml. This can be overrided though. The option `--syst-list` for PROsurf allows fitting with a subset of the systematics in the xml. Note, this cannot be used to define new systematics, just restricting which systematics from the xml list are to be used for the fit. This option takes an arbitrary number of parameters (so long as they are all in the `allowlist` of the xml) and only those systematics given in this list are used for the fit.

Similar to the option above, the option `--exclude-systs` can be used to change which systematics are used in the fit. In this case, we are instead excluding systematics instead of including them. If `--exclude-systs` is used, all the systematics in the xml are used except those in this list. Similar to `--syst-list`, any number of paramters may be given with this option, but all systematics in the list must be in the xml. This option excludes `--syst-list`, so only one of these two options may be used for a given fit.

By default PROsurf will fit Asimov data assuming no oscillations. To make a sensitivity with an injected signal the `--inject` option can be used. `--inject` takes two values right now, the first being the sin^22theta_mumu value and the second being the deltam^2 value. *Note for developers*: We will need to update this once other models are being used.

In addition to injecting a physics signal, we can inject systematic shifts for those systematics we have splines for. The option `--inject-systs` will do this and it takes an even number of arguments. For each pair of arguments the first is the name of the systematic to shift and the second is the value to shift by in sigma.

# Examples

Example 1: Stats only surface on a 100x100 grid with default limits and using event-by-event oscillations.
```
PROsurf -x myxml.xml -g 100 -s --event-by-event
```

Example 2: Stat+syst surface using all systematics in the xml on a 50x70 grid with lower x limit of 1e-2 (default limits otherwise) and using L/E bins for oscillations.
```
PROsurf -x myxml.xml -g 50 70 --xlo 1e-2
```

Example 3: Run a default fit, but with DEBUG verbosity. (NOTE: This will print out a lot of info which is not useful for physics.)
```
PROsurf -x myxml.xml -v 4
```

Example 4: Inject a signal and make a surface with custom limits to calculate the allowed region excluding some systematics. Save the surface to a root file.
```
PROsurf -x myxml.xml --xlims 1e-2 1 --ylo 1e-2 --inject 0.2 4.0 -o allowed_region_surface.root --exclude-systs piminus_Flux GENIEReWeight_SBN_v1_multisim_NormCCMEC
```

Example 5: Shift 2 systematics and use the resulting spectrum to make a surface save to a text file.
```
PROsurf -x myxml.xml --inject-systs GENIEReWeight_SBN_v1_multisigma_RPA_CCQE -0.1 GENIEReWeight_SBN_v1_multisigma_NormCCMEC 0.8 -o shifted_rpa_normccmec.txt
```

Example 6: Fit only a single systematic.
```
PROsurf -x myxml.xml --syst-list piplus_Flux
```