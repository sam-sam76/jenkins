pipeline{
  agent any
  experiment{
    PYTHON = 'C:\Users\STUDENT\AppData\Local\Programs\Python\Python313\python.exe'
    stages{
      stage('1.Checkout code'){
        step{
          Checkout SCM
        }
      }
      stage('2.Build and test application'){
        step{
          echo 'Building application'
          bat '"%PYTHON%" -m py_compile app.py'
        }
      }
      stage('3.Run application'){
        step{
          bat '"%PYTHON%" app.py'
        }
      }
    }
    post{
      success{
        echo 'CI pipeline created successfully'
      }
      failure{ echo 'CI pipeline failed'}
    }
  }
