In **Ecllipse**,

1. Create a new java class that extends AbstractHeadlessTest which is located in the package "**src/test/java/tests/headless/**".

`class DemoHeadlessTest extends AbstractHeadlessTest {`

2. Create a test method annotated with @Test in the above-created class.<br/>
	`@Test`
	`public void testHMac() {`

	2.1. AbstractHeadlessTest contains a method createAndComple(mavenProjectPath) which takes maven project path as an argument and returns MavenProject object containing the classes in the specified path.<br/>
		2.1.1. Create a MavenProject object by specifying the path of the maven project to be analysed using CogniCrypt.<br/>  
		`@Test`<br/>
		`public void testHMac() {`<br/>
			`MavenProject mavenProject = createAndCompile(new File("../Crypto/DemoMavenProject/"));`<br/><br/>

	2.2. AbstractHeadlessTest contains a method createScanner(mavenProject, rulesDir) which takes MavenProject and path to the CrySL rules directory as parameters and returns HeadlessCryptoScanner object.<br/><br/>
		`@Test`<br/>
		`public void testHMac() {`<br/>
			`MavenProject mavenProject = createAndCompile(new File("../Crypto/DemoMavenProject/"));`<br/>
			`HeadlessCryptoScanner scanner = createScanner(mavenProject, "../../src/test/resources/crysl/");`<br/><br/>

	2.3. Above returned HeadlessCryptoScanner object contains a method "exec" which executes CongiCrypt static analysis when invoked.<br/><br/>
	2.4. Before we invoke "exec", we have to specify the expected errors that might occur on running the analysis over the specified maven project.<br/>
		2.4.1 This can be done using setErrorsCount(methodSignature, errorType, errorCount) method which takes method signature, type of the error (TypeStateError, ConstraintError, e.t.c.) and count the specific error in the method.<br/>
		2.4.2 All the expected errors can be specified using setErrorsCount before "exec" is called.<br/><br/>
		`@Test`<br/>
		`public void testHMac() {`<br/>
			`MavenProject mavenProject = createAndCompile(new File("../Crypto/DemoMavenProject/"));`<br/>
			`HeadlessCryptoScanner scanner = createScanner(mavenProject, "../../src/test/resources/crysl/");`<br/>
			`setErrorsCount("<DemoMavenProject.CipherTest: void testCipherOne()>", ConstraintError.class, 1);`<br/>
			`setErrorsCount("<DemoMavenProject.CipherTest: void testCipherOne()>", TypeStateError.class, 1);`<br/>
			`setErrorsCount("<DemoMavenProject.CipherTest: void testCipherOne()>", RequiredPredicateError.class, 2);`<br/><br/>

	2.5. Analysis is run when HeadlessCryptoScanner.exec() is invoked.<br/><br/>
		`@Test`<br/>
		`public void testHMac() {`<br/>
			`MavenProject mavenProject = createAndCompile(new File("../Crypto/DemoMavenProject/"));`<br/>
			`HeadlessCryptoScanner scanner = createScanner(mavenProject, "../../src/test/resources/crysl/");`<br/>
			`setErrorsCount("<DemoMavenProject.CipherTest: void testCipherOne()>", ConstraintError.class, 1);`<br/>
			`setErrorsCount("<DemoMavenProject.CipherTest: void testCipherOne()>", TypeStateError.class, 1);`<br/>
			`setErrorsCount("<DemoMavenProject.CipherTest: void testCipherOne()>", RequiredPredicateError.class, 2);`<br/>
			`scanner.exec();`<br/><br/>

	2.6. Actual errors are verified with expected errors by calling assertErrors() method provided by AbstractHeadlessTest.<br/><br/>
		`@Test`<br/>
		`public void testHMac() {`<br/>
			`MavenProject mavenProject = createAndCompile(new File("../Crypto/DemoMavenProject/"));`<br/>
			`HeadlessCryptoScanner scanner = createScanner(mavenProject, "../../src/test/resources/crysl/");`<br/>
			`setErrorsCount("<DemoMavenProject.CipherTest: void testCipherOne()>", ConstraintError.class, 1);`<br/>
			`setErrorsCount("<DemoMavenProject.CipherTest: void testCipherOne()>", TypeStateError.class, 1);`<br/>
			`setErrorsCount("<DemoMavenProject.CipherTest: void testCipherOne()>", RequiredPredicateError.class, 2);`<br/>
			`scanner.exec();`<br/>
			`assertErrors();`<br/>
		`}`<br/>
`}`<br/><br/>

3. To run the headless test written, maven home path should be specified as an argument. To do the following, <br/>
	3.1. Go to Run -> Run Configurations...<br/>
	3.2. Select the respective test under JUnit.<br/>
	3.3. Select (x)= Arguments tab shown in the right window<br/>
	3.4. Under VM arguments specify the following,<br/>
		**-ea -Dmaven.home=<maven_home_path> -Xss100M -Xmx8g**<br/>
	3.5. Click Apply and Run.<br/>