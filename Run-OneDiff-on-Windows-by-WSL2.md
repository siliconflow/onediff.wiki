## 1. Install WSL2
If you have NVIDIA GPU driver installed locally, then you can use it directly in WSL. If not, please install the graphics card driver first.

1、Install WSL with the following command:
``` 
wsl --install
```
After successful execution, the result will look like this:
![image](https://github.com/siliconflow/onediff/assets/117806079/7b380492-42a3-44c0-bb44-2ce348e8b3ca)

2、Enable the Linux subsystem with administrator privileges using the following command:
``` 
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
```
After successful execution, the result will look like this:
![image-6](https://github.com/siliconflow/onediff/assets/117806079/b9a8eff5-cd49-407d-a6f9-73069d6829d2)

3、Enable the Virtual Machine feature with administrator privileges using the following command:
``` 
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
```
After successful execution, the result will look like this:
![image-2](https://github.com/siliconflow/onediff/assets/117806079/843f1b9b-ead8-4274-af0b-7262b77196de)

4、Set the default version of WSL to 2 with administrator privileges using the following command:
``` 
wsl --set-default-version 2
```
After successful execution, the result will look like this:<br>
![image-3](https://github.com/siliconflow/onediff/assets/117806079/387910d2-4d15-46bf-a3da-f1761909c50f)

5、After restarting the computer, you can download the Ubuntu system from the Microsoft Store as shown below:
![image-4](https://github.com/siliconflow/onediff/assets/117806079/0fa4e4b7-b2d3-46ef-a903-0d4fac563554)


6、Next, you can open the Ubuntu system as shown in the following image:
![image-5](https://github.com/siliconflow/onediff/assets/117806079/9df02479-ec3c-40b1-a375-cb47e85bb86d)
![image-7](https://github.com/siliconflow/onediff/assets/117806079/8dde1fcb-0dff-425b-b7b2-84033801da41)


>**_NOTE:_**If you run into such a problem `` Prompt when WSL2 starts: The referenced object type does not support the attempted operation``Here are some things you can try\
https://github.com/microsoft/WSL/issues/4177#issuecomment-1429113508 

## 2. Install OneDiff

After you have set up the Ubuntu system, the subsequent steps are exactly the same as installing and using OneDiff on Linux. For detailed steps, please refer to [URL](#reference) below.
![image-1](https://github.com/siliconflow/onediff/assets/117806079/fd5b1f80-5da2-4b90-aad3-497870281065)

## References
https://learn.microsoft.com/zh-cn/windows/wsl/install <br>
https://github.com/siliconflow/onediff/blob/main/README.md