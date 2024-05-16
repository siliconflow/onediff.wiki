## 1. Install WSL2
If you have NVIDIA GPU driver installed locally, then you can use it directly in WSL. If not, please install the graphics card driver first.

1、Install WSL with the following command:
``` 
wsl --install
```
After successful execution, the result will look like this:\
![image](https://github.com/siliconflow/onediff/assets/117806079/48af3a08-7634-4faa-a73c-9ec912ea302c)

2、Enable the Linux subsystem with administrator privileges using the following command:
``` 
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
```
After successful execution, the result will look like this:\
![image](https://github.com/siliconflow/onediff/assets/117806079/8ff41b45-af55-44f5-a7be-2a60b52f9c0e)

3、Enable the Virtual Machine feature with administrator privileges using the following command:
``` 
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
```
After successful execution, the result will look like this:\
![image](https://github.com/siliconflow/onediff/assets/117806079/6c70a25f-05fb-4570-b995-147aae3daecb)

4、Set the default version of WSL to 2 with administrator privileges using the following command:
``` 
wsl --set-default-version 2
```
After successful execution, the result will look like this:<br>
![image](https://github.com/siliconflow/onediff/assets/117806079/0ba5052d-641b-42ce-91f2-3d13b0673096)

5、After restarting the computer, you can download the Ubuntu system from the Microsoft Store as shown below:
![image](https://github.com/siliconflow/onediff/assets/117806079/988480c6-cc8a-4e0f-b332-8c8009224d48)

6、Next, you can open the Ubuntu system as shown in the following image:
![image](https://github.com/siliconflow/onediff/assets/117806079/e046236f-fc41-4eb2-ba71-1081abd18083)
![image-7](https://github.com/siliconflow/onediff/assets/117806079/8dde1fcb-0dff-425b-b7b2-84033801da41)

>**_NOTE:_**If you run into such a problem `` Prompt when WSL2 starts: The referenced object type does not support the attempted operation``Here are some things you can try\
https://github.com/microsoft/WSL/issues/4177#issuecomment-1429113508 

## 2. Install OneDiff

After you have set up the Ubuntu system, the subsequent steps are exactly the same as installing and using OneDiff on Linux. For detailed steps, please refer to [OneDiff-README.md](https://github.com/siliconflow/onediff/blob/main/README.md).<br>
![image-1](https://github.com/siliconflow/onediff/assets/117806079/fd5b1f80-5da2-4b90-aad3-497870281065)

## 3.Install Stable Diffusion web UI

Please refer to [automatic-installation-on-linux](https://github.com/AUTOMATIC1111/stable-diffusion-webui/blob/master/README.md#automatic-installation-on-linux)  to install Stable Diffusion WebUI on WSL.

After you successfully install Stable Diffusion web UI, you can install the OneDiff extension through the following steps.
```bash
git clone https://github.com/siliconflow/onediff.git
```

Use the following command to install OneDiff for Stable Diffusion web UI.

```
ln -s "$(pwd)/onediff/onediff_sd_webui_extensions" "$(pwd)/stable-diffusion-webui/extensions/onediff_sd_webui_extensions"

cd $(pwd)/stable-diffusion-webui
venv_dir=- bash webui.sh 

# Exit webui server and upgrade some of the components that conflict with onediff.
cd repositories/generative-models && git checkout 9d759324 && cd -
```

Then install the following packages in your environment.

```
pip install -U einops==0.7.0
```

Then go to the cloned Stable Diffusion web UI directory.

```
cd /path/to/your/stable-diffusion-webui
```
Then run the following commands in this folder:

```
python webui.py
```

You can access this address directly to visit Stable Diffusion web UI http://127.0.0.1:7860.

Then to activate OneDiff extension acceleration, follow these steps: 
Select `onediff_diffusion_model` from the Script menu, enter a prompt in the text box (e.g., "a black dog"), and then click the "Generate" button.
![webui_interface](https://github.com/siliconflow/onediff/assets/117806079/868efb0b-ebf2-4d3e-a23b-19c9faf0f161)
![onediff_script](https://github.com/siliconflow/onediff/assets/117806079/7d70c4df-5975-4093-aa74-895c2b9381b4)



## References
https://learn.microsoft.com/zh-cn/windows/wsl/install <br>
https://github.com/siliconflow/onediff/blob/main/README.md