The purpose of this document is to standardize the testing procedure after each build so that some steps are note missed.

## Steps
* install DeDop-core-1.x.x using the binary
* Run DeDop Shell 
  * `dedop -h`
  * `dedop input add <L1A_file>`
  * `dedop run`
  * `dedop output ls`
  * `dedop output inspect <L1B_file>`
    * a new shell should open, which triggers a new Jupyter Notebook page in a browser
    * `Run All` in the Jupyter Notebook
  * `dedop config add new-config`
  * `dedop config cur new-config`
  * `dedop run`
  * `dedop output compare -C default <L1B_file_new-config> <L1B_file_default>`
    * a new shell should open, which triggers a new Jupyter Notebook page in a browser
    * `Run All` in the Jupyter Notebook
