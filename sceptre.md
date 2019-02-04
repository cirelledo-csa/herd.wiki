# [Programmatic creation of Cloudformation using sceptre](https://sceptre.cloudreach.com/latest/docs/index.html)


* use python virtual env, eg:

  ```
  virtualenv -p `which python3` ~/python/venv/sceptre
  ```

* get into python virtual environment

  ```
  source ~/python/venv/sceptre/bin/activate
  ```

* get out of python virtual environment

  ```
  deactivate
  ```

* pre-reqs to install pip modules

  ```
  pip install -r requirements.txt
  ```

# Fun with sceptre

* You need to be in the sceptre directory 

  ```
  cd sceptre
  ```
* this validates and generates a template

  ```
  sceptre --var "region=us-west-2"   --var "iam_role="  --var-file config/variables.yaml validate-template dev src-bucket
  sceptre --var "region=us-west-2"   --var "iam_role="  --var-file config/variables.yaml generate-template dev src-bucket
  ```

* this launches/updates a stack based on the generated template
  ```
  sceptre --var "region=us-west-2"   --var "iam_role="  --var-file config/variables.yaml launch-stack dev src-bucket
  ```
