<ul>
 <li><b> Installing inside a python environment</b></li>
 <ol>
  <li> Install Anaconda 3 (Download from <a href="https://www.anaconda.com/download/#linux" target="_blank">here</a>) </li>
  <li> Create a new environment and activate it
    
    conda create -n <env_name> python=3.5 anaconda
    source activate <env_name>

  </li>  
  <li> Install Tensorflow 

    pip install --ignore-installed --upgrade <package url>
    
   Package urls are available <a target='_blank' href='https://www.tensorflow.org/install/install_linux#the_url_of_the_tensorflow_python_package'>here</a>. Url for the cpu version (python 3.5) is `https://storage.googleapis.com/tensorflow/linux/cpu/tensorflow-1.6.0-cp35-cp35m-linux_x86_64.whl` </li>
  <li> Install Keras 

    pip install keras

  </li>
 
 <li> Install MglTools (<a target='_blank' href='http://mgltools.scripps.edu/downloads'>Source</a>). Make sure
    `pythonsh` command works in the terminal</li>
 <li> Clone the code from Github

   ```git clone -b branch-hassan https://github.com/sirimullalab/dlscore.git```
 
 </li>
 <li> Install AutoDock Vina (<a href='http://vina.scripps.edu/download.html'>Source</a>) </li>
 <li> Run `test_run.sh` to test if everything works. You have to change the path of autodock vina in the shell script. If running on Stampede2 (TACC server), please load the module `intel/18.0.0`
 </ol>

</ul>