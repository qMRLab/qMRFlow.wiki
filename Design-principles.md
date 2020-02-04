## One-process one-container mapping 

Making the most out of a data-driven pipeline engine in terms of modularity is possible using a consistent data standard across similar workflows and abstracting the processes from software selection. qMRFlow achieves the former by adopting Brain Imaging Data Structure [(BIDS)](https://bids.neuroimaging.io/) [for quantitative MRI](https://github.com/bids-standard/bep001). The latter is achieved by incorporating neuroimaging software to constituent processes of the pipeline through Docker containers. Nextflow's ability to orchestrate multiple containers opens up the way for easily changing software responsible for executing the tasks (e.g. use an ANTs or an Elastix container for the `Alignment` process).

### Maintain Dockerfiles and the Docker Images for qMRFlow preprocessing 

`qMRLab` is the primary software for qMRI processing in `qMRFlow`. It comes with [systematically released Docker Images](https://hub.docker.com/u/qmrlab), ensuring a stable environment that includes a known version of the software.

For the remaining processes, Dockerfiles and respective images will be hosted by qMRFlow for traceability:   

```
[qMRFlow]
├── Docker
│   │── $image_name
│   │   ├── Dockerfile
|   |   ├── build.sh 
```

Built images are pushed to [DockerHub](https://hub.docker.com/u/qmrlab) under `qMRLab` organization (`qmrlab/$image_name:$version).
 
