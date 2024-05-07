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

After you have set up the Ubuntu system, the subsequent steps are exactly the same as installing and using OneDiff on Linux. For detailed steps, please refer to [URL](#reference) below.
![image-1](https://github.com/siliconflow/onediff/assets/117806079/fd5b1f80-5da2-4b90-aad3-497870281065)

## References
https://learn.microsoft.com/zh-cn/windows/wsl/install <br>
https://github.com/siliconflow/onediff/blob/main/README.md