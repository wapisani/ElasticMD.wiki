To install ElasticMD you'll need to have a Python 3.7+ install or the ability to install Python 3.7+. If you need to install Python, I recommend [Anaconda Python 3.11](https://www.anaconda.com/download#downloads) for most desktop/laptop systems. If you're not a fan of the conda system, you should be able to install everything in a venv, but I have not tested this approach and all of my instructions assume use of Anaconda. If you experience issues during the installation, please seek help from your local Python experts before opening an issue on this repository. 

### Installing ElasticMD with Anaconda
1. Install Anaconda and open up an anaconda prompt. Please see the [Conda](https://docs.conda.io/projects/conda/en/latest/index.html) documentation for more information.
2. Create a new conda environment for ElasticMD to live.

   `conda create -n elasticmd python=3.11.5`

3. Install the dependencies into the elasticmd environment.

   `conda install -n elasticmd -c conda-forge piecewise-regression matplotlib scikit-learn numpy pysimplegui`

4. Download or clone the ElasticMD repository to the directory of your choice. To download, go to the ElasticMD [homepage](https://github.com/wapisani/ElasticMD). Then click on the green "<> Code" button then select "Download ZIP". ElasticMD will download and then you'll be able to unzip to the directory of your choice.

5. Activate the elasticmd conda environment. You will need to do this every time you wish to use ElasticMD.

   `conda activate elasticmd`

6. To test if everything is working, open up an anaconda prompt. Change to the directory where ElasticMD is located (but not inside ElasticMD). Run the following command.

   `python -m ElasticMD.gui.shear_analysis_gui`

   You should see a blue window open that looks like this:

   ![image](https://github.com/wapisani/ElasticMD/assets/12666869/f58ebee0-632f-45a9-8592-3d5039885704)

   Click on "Load Data" to load the example data. You should now see this screen:

   ![image](https://github.com/wapisani/ElasticMD/assets/12666869/7f052387-a88a-424d-9298-a1b3cf652877)

   Finally, click on "Fit Shear Modulus & Save Data". If you see the following screen (or something similar), then ElasticMD is working properly!
   
   ![image](https://github.com/wapisani/ElasticMD/assets/12666869/870fa78e-4ad5-4cc2-b582-0f68a5172871)

   
7. You're all good to start using ElasticMD. Please see ["Getting Started"](https://github.com/wapisani/ElasticMD/wiki/Getting-Started).



