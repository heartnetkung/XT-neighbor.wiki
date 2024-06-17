# Overview
- This guide aims to present a step-by-step tutorial for bare-bone installation XT-neighbor on Ubuntu
- To make this guide reproducible, we select Google Cloud as the environment with most steps are performed in command line.
- This guide is divided into 5 steps:
  1. initializing Google Cloud VM
  2. installing prerequisites
  3. checking prerequisites
  4. installing XT-neighbor
  5. running XT-neighbor

# 1. Initializing Google Cloud VM (~2 minutes)
1. Go to Google Console and select "Compute Engine" tab.
2. Click on create VM.
3. Select "Machine Configuration" to be Nvidia Tesla P4 with 1 GPU
4. Select "Boot Disk" to use Ubuntu 24.04 LTS x86/64 and disk size to be 40 GB
5. Select "Firewall" to allow http and https

If done correctly, click on "equivalent code" button which should display the text similar to the following.
```bash
gcloud compute instances create instance-20240616-215823 \
    --project=... \
    --zone=... \
    --machine-type=n1-standard-1 \
    --network-interface=network-tier=PREMIUM,stack-type=IPV4_ONLY,subnet=default \
    --maintenance-policy=TERMINATE \
    --provisioning-model=STANDARD \
    --service-account=... \
    --scopes=https://www.googleapis.com/auth/devstorage.read_only,https://www.googleapis.com/auth/logging.write,https://www.googleapis.com/auth/monitoring.write,https://www.googleapis.com/auth/servicecontrol,https://www.googleapis.com/auth/service.management.readonly,https://www.googleapis.com/auth/trace.append \
    --accelerator=count=1,type=nvidia-tesla-p4 \
    --tags=http-server,https-server \
    --create-disk=auto-delete=yes,boot=yes,device-name=instance-20240616-215823,image=projects/ubuntu-os-cloud/global/images/ubuntu-2404-noble-amd64-v20240615,mode=rw,size=40,type=... \
    --no-shielded-secure-boot \
    --shielded-vtpm \
    --shielded-integrity-monitoring \
    --labels=goog-ec-src=vm_add-gcloud \
    --reservation-affinity=any
```

If everything looks fine, click "create" button.

# 2. Installing Prerequisites (~20 minutes)

```bash
# here are all the commands used to install all prerequisites
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2004/x86_64/cuda-keyring_1.1-1_all.deb
sudo dpkg -i cuda-keyring_1.1-1_all.deb
sudo apt-get update
sudo apt-get -y install cuda-toolkit-12-5
sudo apt-get install -y cuda-drivers
sudo apt install -y nvidia-cuda-toolkit
sudo snap install cmake --classic

# once everything is done reboot to ensure that the driver works properly
sudo reboot
```

# 3. Checking Prerequisites (~2 minutes)
```bash
# check gcc, expect version 13+
gcc --version

# check driver, expect cuda version 12+ and the GPU model name is be displayed correctly
nvidia-smi

# check cmake, expect version 3.29+
cmake --version

# check nvcc, expect version 12
nvcc --version

# check compilation, expect many lines of printing
wget https://raw.githubusercontent.com/heartnetkung/XT-neighbor/main/data/hello.cu
nvcc hello.cu -o hello
./hello
```

# 4. Installing XT-neighbor (~2 minutes)

```bash
# expect no error
git clone https://github.com/heartnetkung/XT-neighbor.git
mkdir -p XT-neighbor/2.0/build
cd XT-neighbor/2.0/build; cmake ..;make
```

# 5. Running XT-neighbor (~1 minutes)

```bash
# expect the program to run properly with 4 lines of output
wget https://raw.githubusercontent.com/heartnetkung/XT-neighbor/main/data/dummy_input.txt
./xt_neighbor -i dummy_input.txt -o output.txt -n 5 -d 1; cat output.txt
```

