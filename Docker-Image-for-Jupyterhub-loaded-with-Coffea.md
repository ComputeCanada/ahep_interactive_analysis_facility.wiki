# Creating and Obtaining Docker Image for Jupyterhub loaded with ROOT, MAT and Coffea

Docker containers provide isolated environments for both development and deployment. This wiki page will go through the procedure to produce a docker image containing the following packages based on the Scientific Linux 7 used at Fermilab.
* Miniconda3 -- providing python3.8
* Coffea
* ROOT 6.24.02
* MAT -- MINERvA's analysis framework
* Jupyterhub with dummy authenticator

The final image can be downloaded at
```
docker pull tejinc/dune_iaf:jupyterhub-dev
```
## The SL7 base image
Using a container preloaded with the necessary software to perform data analysis is a desirable option to scale. 
Docker is the most well-known containerization technology available and that's where we start with. 

Images that contain all the required software can be built from a Dockerfile, but that takes a learning curve. Instead, we can pull a pre-made image that contains the base software stack and update the container as we run it. The updated container can be committed into an image sharable on Docker Hub. 

This page describes the steps we took to build an image with Jupyter Hub and the modified Coffea we will need for DUNE physics analysis. 

First install docker according to [Intall Docker](https://docs.docker.com/engine/install/ubuntu/)

Since Coffea is based on python3, we first pull an image with anaconda3:

`docker pull continuumio/anaconda3`

and run the docker container in an interactive bash session

`docker run -i -t continuumio/anaconda3 /bin/bash`

Once opened, we will see a command prompt (note the ID after @ maybe different): 

`root@8e455a0d8dd2:/#`

We can see that anaconda is installed at `/opt/conda/`. We do the following to install the modified coffea:

```
cd /opt/
git clone https://github.com/tejinc/coffea.git
cd coffea
pip install --editable .[dev]
git checkout dune_dev
```

Now we have the coffea software, the PDUNESchema used for protoDUNE analyzer files, and all its dependencies,  we can exit the container and note its name (for example, `container_name`, find out with `docker ps -a`). The container can be made into an image by

`docker commit container_name repository:tag` where I have set it to be `tejinc/dune_iaf:latest`. I was then able to push this image to docker hub under the same name as `tejinc/dune_iaf:latest`

To use this image, simply run

`docker pull tejinc/dune_iaf:latest` and we can spin up a Jupyter hub server at `localhost:8888` with the following command:

`docker run -it -p 8888:8888 tejinc/dune_iaf /bin/bash -c "mkdir /opt/notebooks && /opt/conda/bin/jupyter lab --ip='*' --port=8888 --no-browser --allow-root"`

For the next step, I will attempt to mount various persistent storage volumes. 