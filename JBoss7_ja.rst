JBoss EAP 7.0を利用する際の注意点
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
      - JBoss EAP 7.0.0
      - PostgreSQL 9.6.1
      - Firefox ESR 38 (38.5.0)
      - Postfix 2.10.1 + Dovecot 2.1.10
      - ActiveMQ 5.13.4

はじめに
====================================================================================================================

JBoss EAP(JBoss Enterprise Application Platform)7.0環境においてTERASOLUNA Server Framework for Java (5.x)を使用する場合、
以下の設定が必要となる。

* \ ``jboss-deployment-structure.xml``\ の作成と設定
* URIエンコーディングの設定
* ファイルアップロードの設定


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
               <module name="org.hibernate.validator" /><!-- (1) -->
               <module name="org.slf4j" /><!-- (2) -->
               <module name="javax.inject.api" /><!-- (3) -->
               <module name="org.jboss.logging" /><!-- (4) -->
               <module name="javax.validation.api" /><!-- (5) -->
           </exclusions>
           <dependencies>
               <module name="org.apache.activemq" /><!-- (6) -->
               <module name="javax.jms.api" /><!-- (6) -->
           </dependencies>
           <exclude-subsystems>
               <subsystem name="jpa" /><!-- (7) -->
               <subsystem name="jaxrs" /><!-- (8) -->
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
     - | JBossのHibernate Validatorモジュールを除外する設定。この設定を行わない場合、Hibernate Validatorが正常に動作しない。
   * - | (2)
     - | JBossのSLF4Jモジュールを除外する設定。この設定を行わない場合、アプリケーションログが正常に出力されない。
   * - | (3)
     - | JBossのjavax.inject.apiモジュールを除外する設定。現段階では除外しなくても問題は無いが、バージョンアップ時にエラーが起こる可能性を避けるために設定する。
   * - | (4)
     - | JBossのloggingモジュールを除外する設定。現段階では除外しなくても問題は無いが、バージョンアップ時にエラーが起こる可能性を避けるために設定する。
   * - | (5)
     - | JBossのjavax.validation.apiモジュールを除外する設定。現段階では除外しなくても問題は無いが、バージョンアップ時にエラーが起こる可能性を避けるために設定する。
   * - | (6)
     - | JBossのjavax.jms.apiおよびorg.apache.activemqモジュールを参照する設定。この設定を行わない場合、Connection Factoryの定義に必要なクラスが存在しないため、ClassNotFoundExceptionが発生する。(JMSプロバイダとしてApache ActiveMQを使う場合は本設定が必要)
   * - | (7)
     - | JBossのJPAサブシステムが働かないように除外する設定。現段階では除外しなくても問題は無いが、バージョンアップ時にエラーが起こる可能性を避けるために設定。(O/R MapperとしてJPAを使う場合は本設定を推奨)
   * - | (8)
     - | JBossのJAX-RSサブシステムが働かないように除外する設定。この設定を行わない場合、WARのデプロイ時にエラーが発生する。

URIエンコーディングの設定
====================================================================================================================
| JBoss環境において、デフォルトのURIエンコーディングはUTF-8に設定されている。
| これを変更するためには、以下の設定が必要となる。

サブシステムundertowの\ ``<http-listener>``\ タグに次のパラメータを追加する

* 設定例

``{JBOSS_HOME}/standalone/configuration/standalone.xml``

.. code-block:: xml

    <!--omitted-->
    
    <subsystem xmlns="urn:jboss:domain:undertow:3.1">
        <buffer-cache name="default"/>
        <server name="default-server">
            <http-listener name="default" url-charset="Shift_JIS" socket-binding="http" redirect-socket="https"/>

            <!--omitted-->

|

上記例では、"Shift_JIS"が適用される。

ファイルアップロードの設定
====================================================================================================================
| JBoss上でServlet 3.0のファイルアップロード機能を使用すると、 リクエストパラメータやファイル名のマルチバイト文字が文字化けすることがある。
| これを回避するためには、エンコーディングの設定が必要となる。

設定方法は、以下を参照されたい。

#. `デプロイされた全てのアプリケーションの文字コードを指定する方法 <#%e3%83%87%e3%83%97%e3%83%ad%e3%82%a4%e3%81%95%e3%82%8c%e3%81%9f%e5%85%a8%e3%81%a6%e3%81%ae%e3%82%a2%e3%83%97%e3%83%aa%e3%82%b1%e3%83%bc%e3%82%b7%e3%83%a7%e3%83%b3%e3%81%ae%e6%96%87%e5%ad%97%e3%82%b3%e3%83%bc%e3%83%89%e3%82%92%e6%8c%87%e5%ae%9a%e3%81%99%e3%82%8b%e6%96%b9%e6%b3%95>`_
#. `各アプリケーションごとに文字コードを指定する方法 <#%e5%90%84%e3%82%a2%e3%83%97%e3%83%aa%e3%82%b1%e3%83%bc%e3%82%b7%e3%83%a7%e3%83%b3%e3%81%94%e3%81%a8%e3%81%ab%e6%96%87%e5%ad%97%e3%82%b3%e3%83%bc%e3%83%89%e3%82%92%e6%8c%87%e5%ae%9a%e3%81%99%e3%82%8b%e6%96%b9%e6%b3%95>`_

デプロイされた全てのアプリケーションの文字コードを指定する方法
--------------------------------------------------------------------------
\ ``default-encoding``\ を使用し、文字コードを指定する。

* 設定例

``{JBOSS_HOME}/standalone/configuration/standalone.xml``

サブシステムundertowの\ ``<servlet-container>``\ タグの次に以下の設定を追加する


.. code-block:: xml

    <!--omitted-->
    <subsystem xmlns="urn:jboss:domain:undertow:3.1">

        <!--omitted-->

        <servlet-container name="default" default-encoding="UTF-8">

|

上記例では、"UTF-8"が適用される。
        
各アプリケーションごとに文字コードを指定する方法
---------------------------------------------------
WEB-INF直下に\ ``jboss-web.xml``\ を作成し、文字コードを指定する。

``WEB-INF/jboss-web.xml``

* 設定例
    
.. code-block:: xml

    <?xml version="1.0" encoding="UTF-8"?>
        <jboss-web xsi:schemaLocation="http://www.jboss.org/j2ee/schema/jboss-web_10_0.xsd" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://www.jboss.com/xml/ns/javaee" version="10.0">
            <default-encoding>UTF-8</default-encoding>
        </jboss-web>

|

上記例では、"UTF-8"が適用される。

なおデプロイされた全てのアプリケーションの文字コードを指定する方法と各アプリケーションごとに文字コードを指定する方法を同時に適用した場合は、そのアプリケーションではjboss-web.xmlに指定したエンコードが優先されることに注意されたい。
