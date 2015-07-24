Migrating from 5.0.0 to 5.0.1
================================================================================

.. only:: html

 .. contents:: Table of contents
    :depth: 2
    :local:

Main changes in 5.0.1
--------------------------------------------------------------------------------

Main changes in version 5.0.1 are following.

* Updated the Spring Framework to 4.1.7
* Updated the JSTL to 1.2.5
* Updated the Spring IO Platform to 1.1.3
* Changed some specifications in common library according to fixing bugs
* Improved blank projects

Updated the Spring Framework to 4.1.7
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
From version 5.0.1, the Spring Framework has been updated to 4.1.7.RELEASE for resolving the security vulnerability.

* [\ `CVE-2015-3192 <http://pivotal.io/security/cve-2015-3192>`_\ ] DoS Attack with XML Input (`SPR-13136 <https://jira.spring.io/browse/SPR-13136>`_\)


Updated the JSTL to 1.2.5
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
From version 5.0.1, the JSTL has been updated to 1.2.5 for resolving the security vulnerability.

* [\ `CVE-2015-0254 <http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2015-0254>`_\ ] XXE and RCE via XSL extension in JSTL XML tags


Updated the Spring IO Platform to 1.1.3
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
From version 5.0.1, the Spring IO Platform has been updated to 1.1.3.RELEASE.
This update is for resolving two security vulnerabilities of the above.
As a result, following libraries has been updated.

* Updated the Spring Security to 3.2.7.RELEASE
* Updated the Spring Data Commons to 1.9.3.RELEASE
* Updated the Spring Data JPA to 1.7.3.RELEASE
* Updated the AspectJ to 1.8.6
* Updated the Jackson to 2.4.6
* Updated the Logback to 1.1.3
* Updated the SLF4J to 1.7.12
* Updated the Hibernate ORM to 4.3.10.Final

Changed some specifications in common library according to fixing bugs
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
From version 5.0.1, some specifications in common library have been changed according to fixing the following bugs in 5.0.0.RELEASE.

* [\ `#285 <https://github.com/terasolunaorg/terasoluna-gfw/issues/285>`_\ ] There are cases that cannot access Code List from the jsp
* [\ `#297 <https://github.com/terasolunaorg/terasoluna-gfw/issues/297>`_\ ] f:query throws ConverterNotFoundException when the target object contains nested field


Improved blank projects
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
From version 5.0.1, some setting files in blank projects have been improved.

* [\ `multi#126 <https://github.com/terasolunaorg/terasoluna-gfw-web-multi-blank/issues/126>`_\ ] [\ `single#99 <https://github.com/terasolunaorg/terasoluna-gfw-web-blank/issues/99>`_\ ] Use property to resolve a log output directory in logback.xml
* [\ `single#105 <https://github.com/terasolunaorg/terasoluna-gfw-web-blank/issues/105>`_\ ] ``logback.xml`` is different between terasoluna-gfw-web-multi-blank and terasoluna-gfw-web-blank
* [\ `multi#110 <https://github.com/terasolunaorg/terasoluna-gfw-web-multi-blank/issues/110>`_\ ] When deploy as root context, can't be go back to the top page
* [\ `multi#131 <https://github.com/terasolunaorg/terasoluna-gfw-web-multi-blank/issues/131>`_\ ] Specify UTF-8 as default encoding to ``<jdbc:script >``


Migration procedures from 5.0.0 to 5.0.1
--------------------------------------------------------------------------------

Migration procedures are as follows.

 .. note:: **Legend**

    | **Required** : This procedure is mandatory.
    | **Required by case** : This procedure is mandatory, if conditions match.
    | **Optional** : This procedure is recommended. Perform it if you feel the need.
    | **-** : This procedure is not required.

**[General]**

.. tabularcolumns:: |p{0.10\linewidth}|p{0.30\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 10 45 15 15 15

    * - Step
      - Procedure
      - MavenMultiple Projects
      - MavenSingle Project
      - EclipseWTP Project
    * - 1.
      - Update dependency libraries
      - **Required**
      - **Required**
      - **Required**


**[Improving Blank project]**

.. tabularcolumns:: |p{0.10\linewidth}|p{0.30\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 10 45 15 15 15

    * - Step
      - Procedure
      - MavenMultiple Projects
      - MavenSingle Project
      - EclipseWTP Project
    * - 2.
      - Apply improving of log output directory settings
      - Optional
      - Optional
      - Optional
    * - 3.
      - Apply fixes of some log settings
      - \-
      - Optional
      - Optional
    * - 4.
      - Apply fixes of URL for back to top page
      - **Required by case**
      - \-
      - \-
    * - 5.
      - Apply improving of character encoding setting of ``<jdbc:script>``
      - Optional
      - \-
      - \-


[Step 1] Update dependency libraries
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Update TERASOLUNA Server Framework for Java (5.x) Common Library and dependency libraries.


.. tabularcolumns:: |p{0.35\linewidth}|p{0.25\linewidth}|p{0.25\linewidth}|p{0.15\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 35 25 25 15

    * - Library Name
      - From version
      - To version
      - Remarks
    * - TERASOLUNA Server Framework for Java (5.x) Common Library
      - 5.0.0.RELEASE
      - **5.0.1.RELEASE**
      -
    * - Spring Framework
      - 4.1.4.RELEASE
      - **4.1.7.RELEASE**
      -
    * - Spring Security
      - 3.2.5.RELEASE
      - **3.2.7.RELEASE**
      -
    * - Spring Data Commons
      - 1.9.1.RELEASE
      - **1.9.3.RELEASE**
      -
    * - Spring Data JPA
      - 1.7.1.RELEASE
      - **1.7.3.RELEASE**
      -
    * - Hibernate
      - 4.3.7.Final
      - **4.3.10.Final**
      -
    * - AspectJ
      - 1.8.4
      - **1.8.6**
      -
    * - Logback
      - 1.1.2
      - **1.1.3**
      -
    * - SLF4J
      - 1.7.8
      - **1.7.12**
      -
    * - Jackson
      - 2.4.4
      - **2.4.6**
      -
    * - JSTL
      - 1.2
      - **1.2.5**
      -


**[Procedure's required cases]**

This procedure is required.
With this update, two security vulnerabilities and common library's bug fixes has been resolved.

[Step 1-1] Using Maven Multiple Projects
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

This update procedure is for the projects which are generated by using
`mvn archetype <https://github.com/terasolunaorg/terasoluna-gfw-web-multi-blank>`_.

Update pom file in your parent project.
(``$YOUR_MULTIPLE_PROJECT_ROOT/pom.xml``)

.. code-block:: xml

    <!-- omitted -->
    <parent>
        <groupId>org.terasoluna.gfw</groupId>
        <artifactId>terasoluna-gfw-parent</artifactId>
        <version>5.0.1.RELEASE</version> <!-- ### Need to edit ### -->
    </parent>
    <!-- omitted -->

[Step 1-2] Using Maven Single Project
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

This update procedure is for projects that are generated by using
`mvn archetype <https://github.com/terasolunaorg/terasoluna-gfw-web-blank>`_
or downloaded from the `release
site <https://github.com/terasolunaorg/terasoluna-gfw-web-blank/releases/>`_.

Update pom file in your project. (``$YOUR_SINGLE_PROJECT/pom.xml``)

.. code-block:: xml

    <!-- omitted -->
    <parent>
        <groupId>org.terasoluna.gfw</groupId>
        <artifactId>terasoluna-gfw-parent</artifactId>
        <version>5.0.1.RELEASE</version> <!-- ### Need to edit ### -->
    </parent>
    <!-- omitted -->

[Step 1-3] Using Eclipse WTP Project
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

This update procedure is for Eclipse WTP project which is downloaded
from the `release site <https://github.com/terasolunaorg/terasoluna-gfw-web-blank/releases/>`_.

For update procedures, refer to `Update libraries for using Eclipse WTP Project <#update-libraries-for-using-eclipse-wtp-project>`_ .


[Step 2] Apply improving of log output directory settings
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
From version 5.0.1, a log output directory setting has been improved to use a placeholder.
For the information, refer to the `GitHub multi#126 <https://github.com/terasolunaorg/terasoluna-gfw-web-multi-blank/issues/126>`_ or `GitHub single#99 <https://github.com/terasolunaorg/terasoluna-gfw-web-blank/issues/99>`_ .
With this improving, log output directory can be specified using Java System property(``-D<name>=<value>``).

**[Procedure's required cases]**

This procedure is optional. Perform next modification, if feel the need.


**[Modification method]**

Modify to use a placeholder(``${app.log.dir:-log}``) at one of the following files.

* ``$YOUR_MULTIPLE_PROJECT_ROOT/xxx-env/src/main/resources/logback.xml``
* ``$YOUR_SINGLE_PROJECT/src/main/resources/logback.xml``
* ``$YOUR_ECLIPSE_WTP_PROJECT/src/main/resources/logback.xml``

.. code-block:: xml

    <file>${app.log.dir:-log}/projectName-application.log</file> <!-- ### Need to edit ### -->

**[For reference]**

In version 5.0.0, default setting is as follows.

.. code-block:: xml

    <file>log/projectName-application.log</file>


[Step 3] Apply fixes of some log settings
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
From version 5.0.1, three log settings of the single blank project has been changed.
For the information, refer to the `GitHub single#105 <https://github.com/terasolunaorg/terasoluna-gfw-web-blank/issues/105>`_ .


**[Procedure's required cases]**

This procedure is optional. Perform next modification, if feel the need.


**[Modification method]**

Modify settings at one of the following files.

* ``$YOUR_SINGLE_PROJECT/src/main/resources/logback.xml``
* ``$YOUR_ECLIPSE_WTP_PROJECT/src/main/resources/logback.xml``

Three changes are as follows.

1. Replace to ``<?xml version="1.0" encoding="UTF-8"?>`` instead of ``<!DOCTYPE logback>``
2. Change the logger level of ``"org.terasoluna.gfw"`` to ``"info"`` instead of ``"debug"``
3. Add the logger settings for ``"jdbc.resultsettable"``

.. code-block:: xml

    <?xml version="1.0" encoding="UTF-8"?> <!-- ### Need to replace ### -->
    <configuration>

        <!-- ... -->

        <logger name="org.terasoluna.gfw">
            <level value="info" /> <!-- ### Need to edit ### -->
        </logger>

        <!-- ... -->

        <!-- only for development -->
        <logger name="jdbc.resultsettable"> <!-- ### Need to add ### -->
            <level value="debug" />
        </logger>

        <!-- ... -->

    </configuration>

**[For reference]**

In version 5.0.0, default setting is as follows.

.. code-block:: xml

    <!DOCTYPE logback>
    <configuration>

        <!-- ... -->

        <logger name="org.terasoluna.gfw">
            <level value="debug" />
        </logger>

        <!-- ... -->

    </configuration>


[Step 4] Apply fixes of URL for back to top page
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
From version 5.0.1, the URL for back to top page has been improved.
For the information, refer to the `GitHub multi#110 <https://github.com/terasolunaorg/terasoluna-gfw-web-multi-blank/issues/110>`_ .

**[Procedure's required cases]**

If the following case is matched, apply next modification.

* If deploy to the root context(``"/"``)


**[Modification method]**

Add the ``"/"`` character after ``${pageContext.request.contextPath}`` at the following file.

* ``$YOUR_MULTIPLE_PROJECT_ROOT/xxx-web/src/main/webapp/WEB-INF/views/layout/header.jsp``

\

 .. note:: About target file

    JSP files that has same implementation are target file.


.. code-block:: jsp

    <a href="${pageContext.request.contextPath}/">projectName</a> <%-- ### Need to edit ### --%>


**[For reference]**

In version 5.0.0, default implementation is as follows.

.. code-block:: jsp

    <a href="${pageContext.request.contextPath}">projectName</a>


[Step 5] Apply improving of character encoding setting of ``<jdbc:script>``
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
From version 5.0.1, the character encoding setting of ``<jdbc:script>`` has been improved.
For the information, refer to the `GitHub multi#131 <https://github.com/terasolunaorg/terasoluna-gfw-web-multi-blank/issues/131>`_ .

**[Procedure's required cases]**

This procedure is optional. Perform next modification, if feel the need.


**[Modification method]**

Add the character encoding setting(``encoding="UTF-8"``) at the following file.

* ``$YOUR_MULTIPLE_PROJECT_ROOT/xxx-env/src//main/resources/META-INF/spring/xxx-env.xml``

.. code-block:: xml

    <jdbc:initialize-database data-source="dataSource"
        ignore-failures="ALL">
        <jdbc:script location="classpath:/database/${database}-schema.sql" encoding="UTF-8" /> <!-- ### Need to edit ### -->
        <jdbc:script location="classpath:/database/${database}-dataload.sql" encoding="UTF-8" /> <!-- ### Need to edit ### -->
    </jdbc:initialize-database>

**[For reference]**

In version 5.0.0, default setting is as follows.

.. code-block:: jsp

    <jdbc:initialize-database data-source="dataSource"
        ignore-failures="ALL">
        <jdbc:script location="classpath:/database/${database}-schema.sql" />
        <jdbc:script location="classpath:/database/${database}-dataload.sql" />
    </jdbc:initialize-database>

|

Appendix for 5.0.1
--------------------------------------------------------------------------------

Update libraries for using Eclipse WTP Project
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

This update procedure is for Eclipse WTP project which is downloaded
from the `release site <https://github.com/terasolunaorg/terasoluna-gfw-web-blank/releases/>`_.

 .. note:: **Legend**

    | **[Table Header]**

    | **Non** : Blank project for none O/R Mapper
    | **MB3** : Blank project for MyBatis 3
    | **JPA** : Blank project for JPA

    | **[Marks]**

    | \* : target for operations

[Step 1]
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""
Download the `Eclipse WTP Project of 5.0.1.RELEASE <https://github.com/terasolunaorg/terasoluna-gfw-web-blank/releases/tag/5.0.1.RELEASE>`_.

[Step 2]
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""
If Eclipse is running, stop the Eclipse.

[Step 3]
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""
Update(delete and add) jar files in ``$YOUR_ECLIPSE_WTP_PROJECT/src/main/webapp/WEB-INF/lib``.

.. tabularcolumns:: |p{0.25\linewidth}|p{0.30\linewidth}|p{0.30\linewidth}|p{0.05\linewidth}|p{0.05\linewidth}|p{0.05\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 25 30 30 5 5 5

    * - Library Name
      - Delete File
      - Add File
      - Non
      - MB3
      - JPA
    * - TERASOLUNA Server Framework for Java (5.x) Common Library
      - terasoluna-gfw-common-5.0.0.RELEASE.jar
      - terasoluna-gfw-common-5.0.1.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - terasoluna-gfw-web-5.0.0.RELEASE.jar
      - terasoluna-gfw-web-5.0.1.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - terasoluna-gfw-security-core-5.0.0.RELEASE.jar
      - terasoluna-gfw-security-core-5.0.1.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - terasoluna-gfw-security-web-5.0.0.RELEASE.jar
      - terasoluna-gfw-security-web-5.0.1.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - terasoluna-gfw-mybatis3-5.0.0.RELEASE.jar
      - terasoluna-gfw-mybatis3-5.0.1.RELEASE.jar
      -
      - \*
      -
    * -
      - terasoluna-gfw-jpa-5.0.0.RELEASE.jar
      - terasoluna-gfw-jpa-5.0.1.RELEASE.jar
      -
      -
      - \*
    * -
      - terasoluna-gfw-jodatime-5.0.0.RELEASE.jar
      - terasoluna-gfw-jodatime-5.0.1.RELEASE.jar
      - \*
      - \*
      - \*
    * - Spring Framework
      - spring-aop-4.1.4.RELEASE.jar
      - spring-aop-4.1.7.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - spring-aspects-4.1.4.RELEASE.jar
      - spring-aspects-4.1.7.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - spring-beans-4.1.4.RELEASE.jar
      - spring-beans-4.1.7.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - spring-context-4.1.4.RELEASE.jar
      - spring-context-4.1.7.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - spring-context-support-4.1.4.RELEASE.jar
      - spring-context-support-4.1.7.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - spring-core-4.1.4.RELEASE.jar
      - spring-core-4.1.7.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - spring-expression-4.1.4.RELEASE.jar
      - spring-expression-4.1.7.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - spring-jdbc-4.1.4.RELEASE.jar
      - spring-jdbc-4.1.7.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - spring-orm-4.1.4.RELEASE.jar
      - spring-orm-4.1.7.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - spring-tx-4.1.4.RELEASE.jar
      - spring-tx-4.1.7.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - spring-web-4.1.4.RELEASE.jar
      - spring-web-4.1.7.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - spring-webmvc-4.1.4.RELEASE.jar
      - spring-webmvc-4.1.7.RELEASE.jar
      - \*
      - \*
      - \*
    * - Spring Data Commons
      - spring-data-commons-1.9.1.RELEASE.jar
      - spring-data-commons-1.9.3.RELEASE.jar
      - \*
      - \*
      - \*
    * - Spring Security
      - spring-security-acl-3.2.5.RELEASE.jar
      - spring-security-acl-3.2.7.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - spring-security-config-3.2.5.RELEASE.jar
      - spring-security-config-3.2.7.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - spring-security-core-3.2.5.RELEASE.jar
      - spring-security-core-3.2.7.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - spring-security-taglibs-3.2.5.RELEASE.jar
      - spring-security-taglibs-3.2.7.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - spring-security-web-3.2.5.RELEASE.jar
      - spring-security-web-3.2.7.RELEASE.jar
      - \*
      - \*
      - \*
    * - Hibernate
      - hibernate-core-4.3.7.Final.jar
      - hibernate-core-4.3.10.Final.jar
      -
      -
      - \*
    * -
      - hibernate-entitymanager-4.3.7.Final.jar
      - hibernate-entitymanager-4.3.10.Final.jar
      -
      -
      - \*
    * - Spring Data JPA
      - spring-data-jpa-1.7.1.RELEASE.jar
      - spring-data-jpa-1.7.3.RELEASE.jar
      -
      -
      - \*
    * - AspectJ
      - aspectjrt-1.8.4.jar
      - aspectjrt-1.8.6.jar
      - \*
      - \*
      - \*
    * -
      - aspectjweaver-1.8.4.jar
      - aspectjweaver-1.8.6.jar
      - \*
      - \*
      - \*
    * - Logback
      - logback-classic-1.1.2.jar
      - logback-classic-1.1.3.jar
      - \*
      - \*
      - \*
    * -
      - logback-core-1.1.2.jar
      - logback-core-1.1.3.jar
      - \*
      - \*
      - \*
    * - SLF4J
      - jcl-over-slf4j-1.7.8.jar
      - jcl-over-slf4j-1.7.12.jar
      - \*
      - \*
      - \*
    * -
      - slf4j-api-1.7.8.jar
      - slf4j-api-1.7.12.jar
      - \*
      - \*
      - \*
    * - Jackson
      - jackson-annotations-2.4.4.jar
      - jackson-annotations-2.4.6.jar
      - \*
      - \*
      - \*
    * -
      - jackson-core-2.4.4.jar
      - jackson-core-2.4.6.jar
      - \*
      - \*
      - \*
    * -
      - jackson-databind-2.4.4.jar
      - jackson-databind-2.4.6.jar
      - \*
      - \*
      - \*
    * -
      - jackson-datatype-joda-2.4.4.jar
      - jackson-datatype-joda-2.4.6.jar
      - \*
      - \*
      - \*
    * - JSTL
      - jstl-1.2.jar
      - \-
      - \*
      - \*
      - \*
    * -
      - \-
      - taglibs-standard-jstlel-1.2.5.jar
      - \*
      - \*
      - \*
    * -
      - \-
      - taglibs-standard-spec-1.2.5.jar
      - \*
      - \*
      - \*
    * -
      - \-
      - taglibs-standard-impl-1.2.5.jar
      - \*
      - \*
      - \*

[Step 4]
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""
Update(delete and add) source jar files in ``$YOUR_ECLIPSE_WTP_PROJECT/src/main/webapp/WEB-INF/libsrc``.

.. tabularcolumns:: |p{0.25\linewidth}|p{0.30\linewidth}|p{0.30\linewidth}|p{0.05\linewidth}|p{0.05\linewidth}|p{0.05\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 25 30 30 5 5 5

    * - Library Name
      - Delete File
      - Add File
      - Non
      - MB3
      - JPA
    * - TERASOLUNA Server Framework for Java (5.x) Common Library
      - terasoluna-gfw-common-5.0.0.RELEASE-sources.jar
      - terasoluna-gfw-common-5.0.1.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - terasoluna-gfw-web-5.0.0.RELEASE-sources.jar
      - terasoluna-gfw-web-5.0.1.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - terasoluna-gfw-security-core-5.0.0.RELEASE-sources.jar
      - terasoluna-gfw-security-core-5.0.1.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - terasoluna-gfw-security-web-5.0.0.RELEASE-sources.jar
      - terasoluna-gfw-security-web-5.0.1.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - terasoluna-gfw-mybatis3-5.0.0.RELEASE-sources.jar
      - terasoluna-gfw-mybatis3-5.0.1.RELEASE-sources.jar
      -
      - \*
      - 
    * -
      - terasoluna-gfw-jpa-5.0.0.RELEASE-sources.jar
      - terasoluna-gfw-jpa-5.0.1.RELEASE-sources.jar
      -
      -
      - \*
    * -
      - terasoluna-gfw-jodatime-5.0.0.RELEASE-sources.jar
      - terasoluna-gfw-jodatime-5.0.1.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - Spring Framework
      - spring-aop-4.1.4.RELEASE-sources.jar
      - spring-aop-4.1.7.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - spring-aspects-4.1.4.RELEASE-sources.jar
      - spring-aspects-4.1.7.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - spring-beans-4.1.4.RELEASE-sources.jar
      - spring-beans-4.1.7.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - spring-context-4.1.4.RELEASE-sources.jar
      - spring-context-4.1.7.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - spring-context-support-4.1.4.RELEASE-sources.jar
      - spring-context-support-4.1.7.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - spring-core-4.1.4.RELEASE-sources.jar
      - spring-core-4.1.7.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - spring-expression-4.1.4.RELEASE-sources.jar
      - spring-expression-4.1.7.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - spring-jdbc-4.1.4.RELEASE-sources.jar
      - spring-jdbc-4.1.7.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - spring-orm-4.1.4.RELEASE-sources.jar
      - spring-orm-4.1.7.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - spring-tx-4.1.4.RELEASE-sources.jar
      - spring-tx-4.1.7.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - spring-web-4.1.4.RELEASE-sources.jar
      - spring-web-4.1.7.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - spring-webmvc-4.1.4.RELEASE-sources.jar
      - spring-webmvc-4.1.7.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - Spring Data Commons
      - spring-data-commons-1.9.1.RELEASE-sources.jar
      - spring-data-commons-1.9.3.RELEASE-sources.jar
      - \*
      - \-
      - \*
    * - Spring Security
      - spring-security-acl-3.2.5.RELEASE-sources.jar
      - spring-security-acl-3.2.7.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - spring-security-config-3.2.5.RELEASE-sources.jar
      - spring-security-config-3.2.7.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - spring-security-core-3.2.5.RELEASE-sources.jar
      - spring-security-core-3.2.7.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - spring-security-taglibs-3.2.5.RELEASE-sources.jar
      - spring-security-taglibs-3.2.7.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - spring-security-web-3.2.5.RELEASE-sources.jar
      - spring-security-web-3.2.7.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - Hibernate
      - hibernate-core-4.3.7.Final-sources.jar
      - hibernate-core-4.3.10.Final-sources.jar
      -
      -
      - \*
    * -
      - hibernate-entitymanager-4.3.7.Final-sources.jar
      - hibernate-entitymanager-4.3.10.Final-sources.jar
      -
      -
      - \*
    * - Spring Data JPA
      - spring-data-jpa-1.7.1.RELEASE-sources.jar
      - spring-data-jpa-1.7.3.RELEASE-sources.jar
      -
      -
      - \*
    * - AspectJ
      - aspectjrt-1.8.4-sources.jar
      - aspectjrt-1.8.6-sources.jar
      - \*
      - \*
      - \*
    * -
      - aspectjweaver-1.8.4-sources.jar
      - aspectjweaver-1.8.6-sources.jar
      - \*
      - \*
      - \*
    * - Logback
      - logback-classic-1.1.2-sources.jar
      - logback-classic-1.1.3-sources.jar
      - \*
      - \*
      - \*
    * -
      - logback-core-1.1.2-sources.jar
      - logback-core-1.1.3-sources.jar
      - \*
      - \*
      - \*
    * - SLF4J
      - jcl-over-slf4j-1.7.8-sources.jar
      - jcl-over-slf4j-1.7.12-sources.jar
      - \*
      - \*
      - \*
    * -
      - slf4j-api-1.7.8-sources.jar
      - slf4j-api-1.7.12-sources.jar
      - \*
      - \*
      - \*
    * - Jackson
      - jackson-annotations-2.4.4-sources.jar
      - jackson-annotations-2.4.6-sources.jar
      - \*
      - \*
      - \*
    * -
      - jackson-core-2.4.4-sources.jar
      - jackson-core-2.4.6-sources.jar
      - \*
      - \*
      - \*
    * -
      - jackson-databind-2.4.4-sources.jar
      - jackson-databind-2.4.6-sources.jar
      - \*
      - \*
      - \*
    * -
      - jackson-datatype-joda-2.4.4-sources.jar
      - jackson-datatype-joda-2.4.6-sources.jar
      - \*
      - \*
      - \*
    * - JSTL
      - jstl-1.2-sources.jar
      - \-
      - \*
      - \*
      - \*
    * -
      - \-
      - taglibs-standard-jstlel-1.2.5-sources.jar
      - \*
      - \*
      - \*
    * -
      - \-
      - taglibs-standard-spec-1.2.5-sources.jar
      - \*
      - \*
      - \*
    * -
      - \-
      - taglibs-standard-impl-1.2.5-sources.jar
      - \*
      - \*
      - \*

[Step 5]
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""
Update the referenced libraries in all of the following files, using replace string.

*  ``$YOUR_ECLIPSE_WTP_PROJECT/.classpath``
*  ``$YOUR_ECLIPSE_WTP_PROJECT/build.xml``

.. tabularcolumns:: |p{0.25\linewidth}|p{0.30\linewidth}|p{0.30\linewidth}|p{0.05\linewidth}|p{0.05\linewidth}|p{0.05\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 25 30 30 5 5 5

    * - Library Name
      - Before
      - After
      - Non
      - MB3
      - JPA
    * - TERASOLUNA Server Framework for Java (5.x) Common Library
      - terasoluna-gfw-common-5.0.0.RELEASE
      - terasoluna-gfw-common-5.0.1.RELEASE
      - \*
      - \*
      - \*
    * -
      - terasoluna-gfw-web-5.0.0.RELEASE
      - terasoluna-gfw-web-5.0.1.RELEASE
      - \*
      - \*
      - \*
    * -
      - terasoluna-gfw-security-core-5.0.0.RELEASE
      - terasoluna-gfw-security-core-5.0.1.RELEASE
      - \*
      - \*
      - \*
    * -
      - terasoluna-gfw-security-web-5.0.0.RELEASE
      - terasoluna-gfw-security-web-5.0.1.RELEASE
      - \*
      - \*
      - \*
    * -
      - terasoluna-gfw-mybatis3-5.0.0.RELEASE
      - terasoluna-gfw-mybatis3-5.0.1.RELEASE
      -
      - \*
      -
    * -
      - terasoluna-gfw-jpa-5.0.0.RELEASE
      - terasoluna-gfw-jpa-5.0.1.RELEASE
      -
      -
      - \*
    * -
      - terasoluna-gfw-jodatime-5.0.0.RELEASE
      - terasoluna-gfw-jodatime-5.0.1.RELEASE
      - \*
      - \*
      - \*
    * - Spring Framework
      - spring-aop-4.1.4.RELEASE
      - spring-aop-4.1.7.RELEASE
      - \*
      - \*
      - \*
    * -
      - spring-aspects-4.1.4.RELEASE
      - spring-aspects-4.1.7.RELEASE
      - \*
      - \*
      - \*
    * -
      - spring-beans-4.1.4.RELEASE
      - spring-beans-4.1.7.RELEASE
      - \*
      - \*
      - \*
    * -
      - spring-context-4.1.4.RELEASE
      - spring-context-4.1.7.RELEASE
      - \*
      - \*
      - \*
    * -
      - spring-context-support-4.1.4.RELEASE
      - spring-context-support-4.1.7.RELEASE
      - \*
      - \*
      - \*
    * -
      - spring-core-4.1.4.RELEASE
      - spring-core-4.1.7.RELEASE
      - \*
      - \*
      - \*
    * -
      - spring-expression-4.1.4.RELEASE
      - spring-expression-4.1.7.RELEASE
      - \*
      - \*
      - \*
    * -
      - spring-jdbc-4.1.4.RELEASE
      - spring-jdbc-4.1.7.RELEASE
      - \*
      - \*
      - \*
    * -
      - spring-orm-4.1.4.RELEASE
      - spring-orm-4.1.7.RELEASE
      - \*
      - \*
      - \*
    * -
      - spring-tx-4.1.4.RELEASE
      - spring-tx-4.1.7.RELEASE
      - \*
      - \*
      - \*
    * -
      - spring-web-4.1.4.RELEASE
      - spring-web-4.1.7.RELEASE
      - \*
      - \*
      - \*
    * -
      - spring-webmvc-4.1.4.RELEASE
      - spring-webmvc-4.1.7.RELEASE
      - \*
      - \*
      - \*
    * - Spring Data Commons
      - spring-data-commons-1.6.4.RELEASE
      - spring-data-commons-1.9.1.RELEASE
      - \*
      - \*
      - \*
    * - Spring Security
      - spring-security-acl-3.2.5.RELEASE
      - spring-security-acl-3.2.7.RELEASE
      - \*
      - \*
      - \*
    * -
      - spring-security-config-3.2.5.RELEASE
      - spring-security-config-3.2.7.RELEASE
      - \*
      - \*
      - \*
    * -
      - spring-security-core-3.2.5.RELEASE
      - spring-security-core-3.2.7.RELEASE
      - \*
      - \*
      - \*
    * -
      - spring-security-taglibs-3.2.5.RELEASE
      - spring-security-taglibs-3.2.7.RELEASE
      - \*
      - \*
      - \*
    * -
      - spring-security-web-3.2.5.RELEASE
      - spring-security-web-3.2.7.RELEASE
      - \*
      - \*
      - \*
    * - Hibernate
      - hibernate-core-4.3.7.Final
      - hibernate-core-4.3.10.Final
      -
      -
      - \*
    * -
      - hibernate-entitymanager-4.3.7.Final
      - hibernate-entitymanager-4.3.10.Final
      -
      -
      - \*
    * - Spring Data JPA
      - spring-data-jpa-1.7.1.RELEASE
      - spring-data-jpa-1.7.3.RELEASE
      -
      -
      - \*
    * - AspectJ
      - aspectjrt-1.8.4
      - aspectjrt-1.8.6
      - \*
      - \*
      - \*
    * -
      - aspectjweaver-1.8.4
      - aspectjweaver-1.8.6
      - \*
      - \*
      - \*
    * - Logback
      - logback-classic-1.1.2
      - logback-classic-1.1.3
      - \*
      - \*
      - \*
    * -
      - logback-core-1.1.2
      - logback-core-1.1.3
      - \*
      - \*
      - \*
    * - SLF4J
      - jcl-over-slf4j-1.7.8
      - jcl-over-slf4j-1.7.12
      - \*
      - \*
      - \*
    * -
      - slf4j-api-1.7.8
      - slf4j-api-1.7.12
      - \*
      - \*
      - \*

[Step 6]
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""
Delete referenced libraries(following jar files) from the settings of Eclipse WTP project.

* ``$YOUR_ECLIPSE_WTP_PROJECT/.classpath``
* ``$YOUR_ECLIPSE_WTP_PROJECT/build.xml``

.. tabularcolumns:: |p{0.30\linewidth}|p{0.55\linewidth}|p{0.05\linewidth}|p{0.05\linewidth}|p{0.05\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 30 55 5 5 5

    * - Library Name
      - Prefix jar file
      - Non
      - MB3
      - JPA
    * - JSTL
      - jstl-1.2
      - \*
      - \*
      - \*

**[Step for all blank projects]**

``.classpath``

.. code-block:: xml

    <!-- ### Need to delete following classpath entries ### -->

    <!-- omitted -->

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/jstl-1.2.jar"
        sourcepath="libsrc/jstl-1.2-sources.jar" />


``build.xml``

.. code-block:: xml

    <!-- ### Need to delete following classpath entries ### -->

    <path id="build.classpath">
        <!-- ... -->
        <pathelement location="${lib.dir}/jstl-1.2.jar"/>
        <!-- ... -->
    </path>


[Step 7]
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""
Add referenced libraries(following jar files) to the settings of Eclipse WTP project.

* ``$YOUR_ECLIPSE_WTP_PROJECT/.classpath``
* ``$YOUR_ECLIPSE_WTP_PROJECT/build.xml``

.. tabularcolumns:: |p{0.30\linewidth}|p{0.55\linewidth}|p{0.05\linewidth}|p{0.05\linewidth}|p{0.05\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 30 55 5 5 5

    * - Library Name
      - Prefix jar file
      - Non
      - MB3
      - JPA
    * - JSTL
      - taglibs-standard-jstlel-1.2.5
      - \*
      - \*
      - \*
    * -
      - taglibs-standard-spec-1.2.5
      - \*
      - \*
      - \*
    * -
      - taglibs-standard-impl-1.2.5
      - \*
      - \*
      - \*

**[Step for all blank projects]**

``.classpath``

.. code-block:: xml

    <!-- ### Need to add following classpath entries ### -->

    <!-- ... -->

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/taglibs-standard-jstlel-1.2.5.jar"
        sourcepath="libsrc/taglibs-standard-jstlel-1.2.5-sources.jar" />

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/taglibs-standard-spec-1.2.5.jar"
        sourcepath="libsrc/taglibs-standard-jstlel-1.2.5-sources.jar" />

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/taglibs-standard-impl-1.2.5.jar"
        sourcepath="libsrc/taglibs-standard-impl-1.2.5-sources.jar" />

    <!-- ... -->

``build.xml``

.. code-block:: xml

    <!-- ### Need to add following classpath entries ### -->

    <path id="build.classpath">
        <!-- ... -->
        <pathelement location="${lib.dir}/taglibs-standard-jstlel-1.2.5.jar"/>
        <pathelement location="${lib.dir}/taglibs-standard-spec-1.2.5.jar"/>
        <pathelement location="${lib.dir}/taglibs-standard-impl-1.2.5.jar"/>
        <!-- ... -->
    </path>
