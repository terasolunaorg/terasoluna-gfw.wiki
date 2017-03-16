JBoss EAP 6を利用する際の注意点
********************************************************************************

.. list-table:: 確認環境のバージョン情報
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
    * - 5.3.0.RELEASE
      - CentOS 7.2
      - OpenJDK 8u111
      - JBoss EAP 6.4.0.CVE-2015-7501
      - PostgreSQL 9.6.1
      - Firefox ESR 38 (38.5.0)
      - Postfix 2.10.1 + Dovecot 2.1.10
      - ActiveMQ 5.13.4

はじめに
====================================================================================================================

JBoss EAP(JBoss Enterprise Application Platform)6環境においてTERASOLUNA Server Framework for Java (5.x)を使用する場合、
以下の設定が必要となる。

* \ ``jboss-deployment-structure.xml``\ の作成と設定
* URIエンコーディングの設定
* ファイルアップロード（Commons FileUpload）の設定


jboss-deployment-structure.xmlの作成と設定
====================================================================================================================

| JBossのサーバモジュールとTERASOLUNA Server Framework for Java (5.x)で使用しているライブラリが競合した場合、JBoss側のモジュールが優先されるため、正常に動作しないことがある。
| そのため、\ ``jboss-deployment-structure.xml``\ を作成し、JBoss側のモジュールを除外（一部、参照）する設定が必要となる。
| \ ``jboss-deployment-structure.xml``\ は、WEB-INF直下に配置する。


``WEB-INF/jboss-deployment-structure.xml``

.. code-block:: xml

   <jboss-deployment-structure>
       <deployment>
           <exclusions>
               <module name="javaee.api" /><!-- (1) -->
               <module name="javax.faces.api" /><!-- (2) -->
               <module name="org.hibernate.validator" /><!-- (3) -->
               <module name="org.jboss.logging" /><!-- (4) -->
               <module name="org.slf4j" /><!-- (5) -->
               <module name="javax.inject.api" /> <!-- (6) -->
           </exclusions>
           <dependencies>
               <module name="javax.annotation.api" /><!-- (7) -->
               <module name="javax.jms.api" /><!-- (8) -->
           </dependencies>
           <exclude-subsystems>
               <subsystem name="jpa" /><!-- (9) -->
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
     - | Bean Validation・JPAのバージョンが競合しエラーが発生するため、Java EEモジュールを除外する。（入力チェックにBean Validationを使う、またはO/R MapperとしてJPAを使う場合は本設定が必要）
   * - | (2)
     - | Bean Validationのバージョンが競合しエラーが発生するため、JavaServer Facesモジュールを除外する。(1)と合わせて設定する必要がある。（入力チェックにBean Validationを使う場合は本設定が必要）
   * - | (3)
     - | Hibernate Validatorが正常に動作しないため、Hibernate Validatorモジュールを除外する。
   * - | (4)
     - | JBoss Loggingのバージョンが競合しエラーが発生するため、JBoss Loggingモジュールを除外する。
   * - | (5)
     - | アプリケーションログが正常に出力されないため、SLF4Jモジュールを除外する。
   * - | (6)
     - | javax.inject.apiのバージョンが競合しエラーが発生する場合があるため、javax.inject.apiモジュールを除外する。（5.3.0.RELEASEでは除外しなくてもエラーは発生しない）
   * - | (7)
     - | \ ``@Resource``\ アノテーションによるインジェクションが動作しないため、javax.annotation.apiモジュールを参照する。
   * - | (8)
     - | クラスパス上にJMSのAPIクラスが必要なため、javax.jms.apiモジュールを参照する。(JMSを使う場合は本設定が必要) [1] 
   * - | (9)
     - | JPAのバージョンが競合しエラーが発生するため、JPAサブシステムが働かないように除外する。(O/R MapperとしてJPAを使う場合は本設定が必要)

| [1]
| アプリケーション内でApache ActiveMQ固有のクラスを使用する場合は、JBossのリソースアダプタの仕組みを利用するために追加したActiveMQモジュールを"javax.jms.api"モジュールと同様の方法で参照する必要がある（JBossのリソースアダプタの仕組みについては、\ `Resource Adapters <https://access.redhat.com/documentation/en-US/JBoss_Enterprise_Application_Platform/6.4/html/Administration_and_Configuration_Guide/Configure_a_Generic_JMS_Resource_Adapter_for_Use_with_a_Third-party_JMS_Provider.html>`_\を参照されたい）。
| なお、ActiveMQに関連するjarファイルをwarファイルの中に含める方法もあるが、この方法での動作検証は行っていない。

URIエンコーディングの設定
====================================================================================================================
| JBoss環境において、リクエストパラメータにマルチバイト文字を含む場合、文字化けが発生する。
| これを回避するためには、以下のURIエンコーディングの設定が必要となる。

#. デフォルトの文字コードを\ ``org.apache.catalina.connector.URI_ENCODING``\ を使用して設定する
#. さらにリクエストごとに文字コード設定している場合、\ ``org.apache.catalina.connector.USE_BODY_ENCODING_FOR_QUERY_STRING``\ を使用してリクエストに文字コードを適用する

設定方法は、以下を参照されたい。

#. `URIにデフォルトの文字コードを指定する方法 <#uri%E3%81%AB%E3%83%87%E3%83%95%E3%82%A9%E3%83%AB%E3%83%88%E3%81%AE%E6%96%87%E5%AD%97%E3%82%B3%E3%83%BC%E3%83%89%E3%82%92%E6%8C%87%E5%AE%9A%E3%81%99%E3%82%8B%E6%96%B9%E6%B3%95>`_
#. `URI中のリクエストパラメータの文字コードに、リクエストの文字コードを適用する方法 <#uri%E4%B8%AD%E3%81%AE%E3%83%AA%E3%82%AF%E3%82%A8%E3%82%B9%E3%83%88%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF%E3%81%AE%E6%96%87%E5%AD%97%E3%82%B3%E3%83%BC%E3%83%89%E3%81%AB%E3%83%AA%E3%82%AF%E3%82%A8%E3%82%B9%E3%83%88%E3%81%AE%E6%96%87%E5%AD%97%E3%82%B3%E3%83%BC%E3%83%89%E3%82%92%E9%81%A9%E7%94%A8%E3%81%99%E3%82%8B%E6%96%B9%E6%B3%95>`_

URIにデフォルトの文字コードを指定する方法
--------------------------------------------------------------------------------
\ ``org.apache.catalina.connector.URI_ENCODING``\ を使用し、URIのデフォルトの文字コードを設定する。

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

URI中のリクエストパラメータの文字コードに、リクエストの文字コードを適用する方法
--------------------------------------------------------------------------------
アプリケーションで\ ``ServletRequest#setCharacterEncoding(String)``\を使用してリクエストごとに文字コード設定を行っている場合、
\ ``org.apache.catalina.connector.USE_BODY_ENCODING_FOR_QUERY_STRING``\を使用して、リクエストの文字コードをURIリクエストパラメータに適応させる。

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

| リクエストに文字コードを設定しない場合は、\ ``org.apache.catalina.connector.URI_ENCODING``\で指定した"UTF-8"が適用される。

|

ファイルアップロード（Commons FileUpload）の設定
====================================================================================================================
| JBoss上でServlet 3.0のファイルアップロード機能を使用すると、 リクエストパラメータやファイル名のマルチバイト文字が文字化けすることがある。
| Commons FileUploadを使用することで、この問題を回避することができる。
| 使用方法は以下ガイドラインの説明を参照。

* http://terasolunaorg.github.io/guideline/5.3.0.RELEASE/ja/ArchitectureInDetail/WebApplicationDetail/FileUpload.html#file-upload-usage-commons-fileupload


