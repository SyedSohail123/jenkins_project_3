In Jenkins UI

Plugins
Credentials
Tools - sonarqube, java, maven, docker

Configure sonarqube
Configure maven + Nexus (Edit pom.xml in source code also) - Global maven settings
Configure email (App password in gmail)




        stage ('File System Scan') {
            steps {
                sh 'trivy fs --format template --template "@contrib/html.tpl" -o trivy-fs-report.html .'
            }
        }




Maven Flag	                    Compiles Tests?	     Runs Tests?	     Behavior When a Test Fails

-Dmaven.test.failure.ignore=true	Yes	                Yes	             Maven finishes with BUILD SUCCESS and lets the next step (like junit) report the failures.
-DskipTests	                        Yes	                No	             Tests are compiled though  execution is completely skipped.
-Dmaven.test.skip=true	            No	                No	             Maven neither compiles nor runs any test files.



sudo growpart /dev/xvda 1
sudo resize2fs /dev/xvda1
