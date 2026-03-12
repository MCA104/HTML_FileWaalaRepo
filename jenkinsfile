pipeline{
  agent any
    stages{
      stage('Checkout'){
        steps{
          git 'https://github.com/MCA104/HTML_FileWaalaRepo'
        }
      }
      stage('Publish'){
        steps{
          publishHTML([allowmissing:true, alwaysLinktoLastBuild:false, keepAll:false, reporDir:'.', reportFles:'test.html', reportName:'YashSingh'])

}
}
}
}
