JBoss EAPを利用する際の注意点
********************************************************************************

.. list-table:: 確認環境のバージョン情報
    :widths: 20 20 20 20 20 20
    :header-rows: 1

    * - terasoluan-gfw
      - OS
      - Java
      - JBoss
      - RDBMS
      - Browser
    * - 5.1.0.RELEASE
      - CentOS 6.5
      - OpenJDK 8u65
      - JBoss EAP 6.4.0.CVE-2015-7501
      - PostgreSQL 9.4.5
      - Firefox ESR 38 (38.5.0)

はじめに
====================================================================================================================

JBoss EAP(JBoss Enterprise Application Platform)環境においてTERASOLUNA Server Framework for Java (5.x)を使用する場合、
以下の設定が必要となる。

* \ ``jboss-deployment-structure.xml``\ の作成と設定
* URIエンコーディングの設定
* ファイルアップロード（Commons FileUpload）の設定


jboss-deployment-structure.xmlの作成と設定
====================================================================================================================

| JBossのサーバライブラリとTERASOLUNA Server Framework for Java (5.x)で使用しているライブラリが競合した場合、JBoss側のライブラリが優先されるため、正常に動作しないことがある。
| そのため、\ ``jboss-deployment-structure.xml``\ を作成し、JBoss側のライブラリを除外（一部、参照）する設定が必要となる。
| \ ``jboss-deployment-structure.xml``\ は、WEB-INF直下に配置する。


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


   * - 項番
     - 説明
   * - | (1)
     - | JBossのJava EEライブラリを除外する設定。Bean Validationライブラリ、JPAライブラリの競合を避けるために設定。
       | この設定を行わない場合、WARのデプロイ時にエラーが発生する。
   * - | (2)
     - | JBossのJavaServer Facesライブラリを除外する設定。Bean Validationライブラリの競合を避けるため、(1)と合わせて設定する必要がある。
   * - | (3)
     - | JBossのSLF4Jライブラリを除外する設定。この設定を行わない場合、アプリケーションログが出力されない。
   * - | (4)
     - | JBossのHibernate Validatorライブラリを除外する設定。この設定を行わない場合、Hibernate Validatorが正常に動作しない。
   * - | (5)
     - | JBossのApache Commons Loggingライブラリを除外する設定。この設定を行わない場合、アプリケーションログにSpring Frameworkのログが出力されない。
   * - | (6)
     - | JBossのjavax.annotation.apiライブラリを参照する設定。この設定を行わない場合、\ ``@Resource``\ アノテーションによるインジェクションが動作しない。
   * - | (7)
     - | JBossのServletライブラリを参照する設定。(1)、(2)を合わせて設定すると、必要なServletライブリも除外されてしまうため、参照設定を個別に追加している。
   * - | (8)
     - | JBossのJPAサブシステムが働かないように除外する設定。この設定を行わない場合、WARのデプロイ時にエラーが発生する。(O/R MapperとしてJPAを使う場合は本設定が必要)


URIエンコーディングの設定
====================================================================================================================
| JBoss環境において、リクエストパラメータにマルチバイト文字を含む場合、文字化けが発生する。
| これを回避するためには、以下のURIエンコーディングの設定が必要となる。

文字コードを固定する場合
--------------------------------------------------------------------------------
文字コードを固定するには、\ ``org.apache.catalina.connector.URI_ENCODING``\ を使用する。

* 設定例

``{JBOSS_HOME}/standalone/configuration/standalone.xml``

\ ``<extensions>``\ タグの次に以下の設定を追加する


.. code-block:: xml

    <!--omitted-->
    </extensions>

    <system-properties>
        <property name="org.apache.catalina.connector.URI_ENCODING" value="UTF-8"/>
    </system-properties>

|

上記例では、"UTF-8"が適用される。


文字コードを固定／動的に設定する場合
--------------------------------------------------------------------------------
| 文字コードを固定、もしくは動的に設定する場合、
| アプリケーションで\ ``ServletRequest#setCharacterEncoding(String)``\ を使用して文字コードを設定し、
| \ ``org.apache.catalina.connector.USE_BODY_ENCODING_FOR_QUERY_STRING=true``\を適用する。

* 設定例

.. code-block:: java

   request.setCharacterEncoding("Windows-31J");

|


``{JBOSS_HOME}/standalone/configuration/standalone.xml``

\ ``<extensions>``\ タグの次に以下の設定を追加する


.. code-block:: xml

    <!--omitted-->
    </extensions>

    <system-properties>
        <property name="org.apache.catalina.connector.USE_BODY_ENCODING_FOR_QUERY_STRING" value="true"/>
    </system-properties>

|

上記例では、"Windows-31J"が適用される。
\ ``ServletRequest#setCharacterEncoding(String)``\ で文字コードを設定しない場合は、デフォルトである"ISO-8859-1"が適用される。


また、\ ``org.apache.catalina.connector.URI_ENCODING``\を使用することで、デフォルト文字コードを設定することができる。

* 設定例

.. code-block:: java

   request.setCharacterEncoding("Windows-31J");

|


``{JBOSS_HOME}/standalone/configuration/standalone.xml``

\ ``<extensions>``\ タグの次に以下の設定を追加する


.. code-block:: xml

    <!--omitted-->
    </extensions>

    <system-properties>
        <property name="org.apache.catalina.connector.URI_ENCODING" value="UTF-8"/>
        <property name="org.apache.catalina.connector.USE_BODY_ENCODING_FOR_QUERY_STRING" value="true"/>
    </system-properties>

|

上記例では、"Windows-31J"が適用される。
\ ``ServletRequest#setCharacterEncoding(String)``\ で文字コードを設定しない場合は、設定したデフォルト文字コードである"UTF-8"が適用される。

|

ファイルアップロード（Commons FileUpload）の設定
====================================================================================================================
| JBoss上でServlet 3.0のファイルアップロード機能を使用すると、 リクエストパラメータやファイル名のマルチバイト文字が文字化けすることがある。
| Commons FileUploadを使用することで、この問題を回避することができる。
| 使用方法は以下ガイドラインの説明を参照。

http://terasolunaorg.github.io/guideline/5.1.0.RELEASE/ja/ArchitectureInDetail/FileUpload.html#file-upload-usage-commons-fileupload


