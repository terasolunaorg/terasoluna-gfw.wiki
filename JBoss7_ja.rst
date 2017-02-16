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
     - | JBossのjavax.jms.apiおよびorg.apache.activemqモジュールを参照する設定。この設定を行わない場合、Connection Factoryの定義に必要なクラスが存在しないため、ClassNotFoundExceptionが発生する。
   * - | (7)
     - | JBossのJPAサブシステムが働かないように除外する設定。現段階では除外しなくても問題は無いが、バージョンアップ時にエラーが起こる可能性を避けるために設定。(O/R MapperとしてJPAを使う場合は本設定を推奨)
   * - | (8)
     - | JBossのJAX-RSサブシステムが働かないように除外する設定。この設定を行わない場合、WARのデプロイ時にエラーが発生する。

URIエンコーディングの設定
====================================================================================================================
| JBoss環境において、デフォルトのURIエンコーディングはUTF-8に設定されている。
| これを変更するためには、以下の設定が必要となる。

サブシステムundertowの<http-listener>タグに次のパラメータを追加する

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

