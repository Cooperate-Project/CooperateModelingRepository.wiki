In order to install the model repository, please adhere to the following steps:

* Download a product that matches your system environment from our [product repository](https://dl.bintray.com/cooperate-project/CooperateModelRepository/bundledProducts/)
  * Note: The latest folder contains the most recent and less stable versions of the repository. The folders named with version numbers are releases and considered stable and for productive use.
* Extract the product anywhere you like
* Create a configuration file: 
  * Create a file cdo-server.xml and store it in the configuration folder
  * You can use the configuration example below as a starting point for your own configuration
  * NOTE 1: The configuration uses a H2 database located in the cdo-storage folder
  * NOTE 2: The initial packages are required to fix some shortcomings of CDO
  * Details on the configuration possibilities can be found in the CDO Wiki
* That is all. You can now run the `cooperateModelRepository` executable

```
<?xml version="1.0" encoding="UTF-8"?>
<cdoServer>

	<acceptor type="tcp" listenAddr="0.0.0.0" port="2036"/>

	<repository name="repo1">

		<property name="overrideUUID" value=""/>
		<property name="supportingAudits" value="true"/>
		<property name="supportingBranches" value="true"/>
		<property name="supportingUnits" value="false"/>
		<property name="checkUnitMoves" value="false"/>
		<property name="ensureReferentialIntegrity" value="false"/>
		<property name="allowInterruptRunningQueries" value="true"/>
		<property name="idGenerationLocation" value="STORE"/>
		<property name="serializeCommits" value="false"/>
		<property name="optimisticLockingTimeout" value="10000"/>

		<initialPackage nsURI="http://www.eclipse.org/ocl/1.1.0/OCL/Expressions"/>
		<initialPackage nsURI="http://www.eclipse.org/ocl/1.1.0/OCL/Types"/>
		<initialPackage nsURI="http://www.eclipse.org/ocl/1.1.0/OCL/Utilities"/>
		<initialPackage nsURI="http:///www.eclipse.org/m2m/qvt/operational/trace.ecore"/>
		<initialPackage nsURI="http://www.eclipse.org/gmf/runtime/1.0.2/notation"/>
		<initialPackage nsURI="http://www.eclipse.org/uml2/5.0.0/UML"/>
		<initialPackage nsURI="http://www.cooperateproject.de/modeling/textual/cls/Cls"/>
		<initialPackage nsURI="http://www.cooperateproject.de/modeling/textual/usecase/Usecase"/>
		<initialPackage nsURI="http://www.eclipse.org/emf/2002/Ecore"/>

		<store type="db">
			<property name="connectionKeepAlivePeriod" value="60"/>
			<property name="readerPoolCapacity" value="20"/>
			<property name="writerPoolCapacity" value="20"/>
			<mappingStrategy type="horizontal">
				<property name="qualifiedNames" value="true"/>
				<property name="withRanges" value="false"/>
			</mappingStrategy>
			<dbAdapter name="h2"/>
			<dataSource class="org.h2.jdbcx.JdbcDataSource" URL="jdbc:h2:cdo-storage/repo1/h2/big"/>
		</store>
	</repository>

</cdoServer>
```