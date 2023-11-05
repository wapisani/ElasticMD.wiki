If you're here, then I'm assuming you've installed ElasticMD and it's working properly. If not, I invite you to visit the Installation [page](https://github.com/wapisani/ElasticMD/wiki/Installation).

ElasticMD can be used to extract thermodynamic data from LAMMPS log files, generate LAMMPS scripts to predict bulk, shear, and elastic moduli (along with Poisson's ratio), and analyze stress-strain data from LAMMPS simulations. However, the analysis GUIs of ElasticMD assume that certain keywords are used in the LAMMPS log files, and thus will only work if the stress-strain data is "coded" properly. If you use the generate functionality of ElasticMD, then you'll be all set for using the analysis GUIs later.

There are two ways to use ElasticMD: in Python scripts or using the two GUIs. To use the GUIs, open either an anaconda prompt or a terminal window, activate the ElasticMD environment (conda: `conda activate elasticmd`), and navigate to the directory containing ElasticMD. To use the uniaxial analysis GUI, run the command `python -m ElasticMD.gui.uniaxial_analysis_gui`. To use the shear analysis GUI, run the command `python -m ElasticMD.gui.shear_analysis_gui`.

To use ElasticMD in Python scripts you will need to run the scripts in the elasticmd environment either in a terminal or in an IDE such as VS Code or Spyder (if using Spyder you will need to install the spyder-kernels `conda install -n elasticmd -c conda-forge spyder-kernels` and then set Spyder to use the elasticmd env in Preferences -> Python Interpreter).

The quick way to get going with ElasticMD in Python scripts is by adding these three lines to your Python script:

```python
import sys
sys.path.insert(0,r'F:\path\to\directory\containing\ElasticMD')
import ElasticMD
```
And now you have the power of ElasticMD at your fingertips! For more information on specific functionality, please see the tutorials.