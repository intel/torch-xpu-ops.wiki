# Git Practice
* When you develop on a branch, use `rebase` instead of `merge` because `merge` may flood the actual new commits on `main` branch. 

# Debug Practice
## Debug from python script into c++ code in vs code (remote ssh)
### Steps
1. Pick PR: https://github.com/intel/torch-xpu-ops/pull/1671 at the time being.
2. Build debug version of pytorch:
   * export DEBUG=1
   * export BUILD_SEPARATE_OPS=ON (https://github.com/intel/torch-xpu-ops/blob/main/CMakeLists.txt#L92)
   * python setup.py develop 2>&1 | tee build.log
3. [Mixed Language Debugging (Python and C++)](https://www.youtube.com/watch?v=KhuMRDY4BeU) or [Python C++ Debugger](https://marketplace.visualstudio.com/items?itemName=benjamin-simmonds.pythoncpp-debug), both work. 
4. Fix gdb attach permission issue: Superuser access is required to attach to a process. Attaching as superuser can potentially harm your computer. Do you want to continue? [y/N]  
` echo 0 | sudo tee /proc/sys/kernel/yama/ptrace_scope `

### Example Snapshots
* launch.json
![image](https://github.com/user-attachments/assets/847a58b9-0a84-46da-b835-aad85ec0dc36)

* break point in python script
![image](https://github.com/user-attachments/assets/78e61e07-ca57-4829-a11d-6390cffbc4c3)

* break point in c++ code
![image](https://github.com/user-attachments/assets/b608f465-c0ad-454f-b69d-79a0083e3363)





