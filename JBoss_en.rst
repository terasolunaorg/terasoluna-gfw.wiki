Precautions while using JBoss EAP
********************************************************************************

.. list-table:: Version information of check environment
    :widths: 12 12 12 14 12 12 14 12
    :header-rows: 1

    * - terasoluan-gfw
      - OS
      - Java
      - JBoss
      - RDBMS
      - Browser
      - Mail Server
      - Message Queue
    * - 5.2.0.RELEASE
      - CentOS 6.5
      - OpenJDK 8u91
      - JBoss EAP 6.4.0.CVE-2015-7501
      - PostgreSQL 9.5.3
      - Firefox ESR 38 (38.5.0)
      - Postfix 2.6.6 + Dovecot 2.0.9
      - ActiveMQ 5.12.3

Introduction
====================================================================================================================

When TERASOLUNA Server Framework for Java (5.x) is used in the JBoss EAP (JBoss Enterprise Application Platform) environment, following configuration is required.


* Creating and configuring \ ``jboss-deployment-structure.xml``\ 
* Configuration of URI encoding
* Configuration of file upload (Commons FileUpload)


Creating and configuring jboss-deployment-structure.xml
====================================================================================================================

| When JBoss server library and the library used by TERASOLUNA Server Framework for Java (5.x) are in conflict, it may not work properly as JBoss side library takes precedence.
| Therefore, \ ``jboss-deployment-structure.xml``\  must be created and configuration must be set excluding JBoss library (refer "Part").
| \ ``jboss-deployment-structure.xml``\  is placed directly under WEB-INF.


``WEB-INF/jboss-deployment-structure.xml``

.. code-block:: xml

   <jboss-deployment-structure>
       <deployment>
           <exclusions>
               <module name="javaee.api" /><!-- (1) -->
               <module name="javax.faces.api" /><!-- (2) -->
               <module name="org.slf4j" /><!-- (3) -->
               <module name="org.hibernate.validator" /><!-- (4) -->
               <module name="org.apache.commons.logging" /><!-- (5) -->
           </exclusions>
           <dependencies>
               <module name="javax.annotation.api" /><!-- (6) -->
               <module name="javax.servlet.api" /><!-- (7) -->
               <module name="javax.servlet.jsp.api" /><!-- (7) -->
           </dependencies>
           <exclude-subsystems>
             <subsystem name="jpa" /><!-- (8) -->
           </exclude-subsystems>
       </deployment>
   </jboss-deployment-structure>


.. tabularcolumns:: |p{0.10\linewidth}|p{0.80\linewidth}|
.. list-table::
   :header-rows: 1
   :widths: 10 80


   * - Sr. No.
     - Description
   * - | (1)
     - | Configuration which excludes Java EE library of JBoss. Configuration to avoid conflict between Bean Validation library and JPA library.
       | If this configuration is not set, an error occurs during deployment of WAR.
   * - | (2)
     - | Configuration which excludes JavaServer Faces library of JBoss. It must be set together with (1) to avoid conflict with Bean Validation library.
   * - | (3)
     - | Configuration which excludes SLF4J library of JBoss. If this configuration is not set, application log is not output.
   * - | (4)
     - | Configuration which excludes Hibernate Validator library of JBoss. If this configuration is not set, Hibernate Validator does not work properly.
   * - | (5)
     - | Configuration which excludes Apache Commons Logging library of JBoss. If this configuration is not set, Spring Framework log is not output in the application log.
   * - | (6)
     - | Configuration which refers javax.annotation.api library of JBoss. If the configuration is not set, injection using \ ``@Resource``\  annotation does not work properly.
   * - | (7)
     - | Configuration which refers Servlet library of JBoss. If (1) and (2) are configured together, even the required Servlet library is removed, hence reference settings must be individually added.
   * - | (8)
     - | Configuration to exclude JPA sub-system of JBoss so as to disable its operation. If this configuration is not set, an error occurs during deployment of WAR. (this configuration is required while using JPA as O/R Mapper)


Configuration of URI encoding
====================================================================================================================
| Garbling occurs when multi-byte characters are included in the request parameter, in JBoss environment.
| To avoid this garbling, following configuration of URI encoding is necessary.


``{JBOSS_HOME}/standalone/configuration/standalone.xml``

Following configuration is added next to \ ``<extensions>``\  tag.


.. code-block:: xml

    </extensions>

    <system-properties>
        <property name="org.apache.catalina.connector.URI_ENCODING" value="UTF-8"/>
        <property name="org.apache.catalina.connector.USE_BODY_ENCODING_FOR_QUERY_STRING" value="true"/>
    </system-properties>


Configuration of file upload (Commons FileUpload)
====================================================================================================================
| If file upload function of Servlet 3.0 is used on JBoss, multi-byte characters of request parameter and file name may get garbled.
| This issue can be resolved by using Commons FileUpload.
| Refer description of guideline given below for how to use.

http://terasolunaorg.github.io/guideline/5.1.0.RELEASE/ja/ArchitectureInDetail/FileUpload.html#file-upload-usage-commons-fileupload


