**Run an Ultimate test suite**
 1. Switch to the folder `trunk/source/BA_MavenParentUltimate`
 1. Execute `mvn clean integration-test -X -Pmanualtest -Dtest=MyUltimateTestSuite`, where `MyUltimateTestSuite` is a class that extends UltimateTestSuite

The results are written to the following folder.
`trunk/source/UltimateTest/target/surefire-reports`
Note that if you invoke Maven with the ''clean'' argument all files in this folder will be deleted.

If you want to run your tests with assertions enabled (-ea) you have to execute the following command instead.

`_JAVA_OPTIONS="-enableassertions" mvn clean integration-test -X -Pmanualtest -Dtest=MyUltimateTestSuite`