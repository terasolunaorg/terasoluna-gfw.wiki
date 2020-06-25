JBoss EAP 7を利用する際の注意点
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
    * - 5.6.0.RELEASE
      - Red Hat Enterprise Linux 7.6
      - Red Hat OpenJDK 11.0.5
      - JBoss EAP 7.2.0
      - PostgreSQL 11.5
      - Firefox ESR 68 (68.2.0esr)
      - Postfix 3.4.7 + Dovecot 2.3.7
      - ActiveMQ 5.15.11

はじめに
====================================================================================================================

JBoss EAP(JBoss Enterprise Application Platform)7環境においてTERASOLUNA Server Framework for Java (5.x)を使用する場合、
以下の設定が必要となる。

* \ ``jboss-deployment-structure.xml``\ の作成と設定
* サーブレットコンテナのデフォルトエンコーディングの設定(JBoss EAP 7.1.0以前を使用する場合)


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
               <module name="javax.jms.api" /><!-- (6) -->
           </dependencies>
           <exclude-subsystems>
               <subsystem name="jaxrs" /><!-- (7) -->
               <subsystem name="jpa" /><!-- (8) -->
               <subsystem name="logging" /><!-- (9) -->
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
     - | Hibernate Validatorが正常に動作しないため、Hibernate Validatorモジュールを除外する。
   * - | (2)
     - | アプリケーションログが正常に出力されないため、SLF4Jモジュールを除外する。
   * - | (3)
     - | javax.inject.apiのバージョンが競合しエラーが発生する場合があるため、javax.inject.apiモジュールを除外する。（5.3.0.RELEASEでは除外しなくてもエラーは発生しない）
   * - | (4)
     - | JBoss Loggingのバージョンが競合しエラーが発生する場合があるため、JBoss Loggingモジュールを除外する。（5.3.0.RELEASEでは除外しなくてもエラーは発生しない）
   * - | (5)
     - | javax.validation.apiのバージョンが競合しエラーが発生する場合があるため、javax.validation.apiモジュールを除外する。（5.3.0.RELEASEでは除外しなくてもエラーは発生しないが、入力チェックにBean Validationを使う場合は本設定を推奨）
   * - | (6)
     - | クラスパス上にJMSのAPIクラスが必要なため、javax.jms.apiモジュールを参照する。(JMSを使う場合は本設定が必要) [1] 
   * - | (7)
     - | Jacksonのバージョンが競合しエラーが発生するため、JAX-RSサブシステムが働かないように除外する。(Jacksonを使う場合は本設定が必要)
   * - | (8)
     - | javax.persistence.api・Javassistのバージョンが競合しエラーが発生する場合があるため、JPAサブシステムが働かないように除外する。(5.3.0.RELEASEでは除外しなくてもエラーは発生しないが、O/R MapperとしてJPAを使う場合は本設定を推奨)
   * - | (9)
     - | アプリケーションログにJPAのデバッグ・トレースログが正常に出力されない場合、LOGGINGサブシステムが働かないように除外する。(O/R MapperとしてJPAを使う場合は本設定を推奨) [2] 

| [1]
| アプリケーション内でApache ActiveMQ固有のクラスを使用する場合は、JBossのリソースアダプタの仕組みを利用するために追加したActiveMQモジュールを"javax.jms.api"モジュールと同様の方法で参照する必要がある（JBossのリソースアダプタの仕組みについては、\ `Resource Adapters <https://access.redhat.com/documentation/en-us/red_hat_jboss_enterprise_application_platform/7.0/html/configuring_messaging/resource_adapters>`_\を参照されたい）。
| なお、ActiveMQに関連するjarファイルをwarファイルの中に含める方法もあるが、この方法での動作検証は行っていない。

| [2]
| Servlet 3.0のファイルアップロード機能を利用する場合、アップロードされたファイルの削除において以下のようなログが出力される可能性がある。
| 実際にファイルがメモリまたはストレージに滞留することは確認されておらず、影響はないと考えられるが、問題がある場合はCommons FileUploadの利用も検討されたい。

.. code-block:: console

    level:WARN 	logger:o.s.w.m.support.StandardServletMultipartResolver	message:Failed to perform cleanup of multipart items java.lang.IllegalStateException: UT010057: multipart config was not present on Servlet


サーブレットコンテナのデフォルトエンコーディングの設定
====================================================================================================================
| **JBoss EAP 7.1.0以前を使用する場合のみ、この設定を行ってください。**

| JBoss上でServlet 3.0のファイルアップロード機能を使用すると、ファイル名のマルチバイト文字が文字化けすることがある。
| これを回避するためには、エンコーディングの設定が必要となる。
| WEB-INF直下に\ ``jboss-web.xml``\ を作成し、文字コードを指定する。

``WEB-INF/jboss-web.xml``

* 設定例
    
.. code-block:: xml

    <?xml version="1.0" encoding="UTF-8"?>
    <jboss-web xsi:schemaLocation="http://www.jboss.org/j2ee/schema/jboss-web_10_0.xsd"
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xmlns="http://www.jboss.com/xml/ns/javaee" version="10.0">
        <default-encoding>UTF-8</default-encoding>
    </jboss-web>

|

上記例では、"UTF-8"が適用される。


JAXBのクラス競合への対応
================================================================================

| 5.6.0で利用しているDozer 6.5.0およびHibernate ORM 5.4.10についての注意点である。
| 事象が確認されているため記載するが、アプリケーションの実装や実行環境により必ず発生するとは限らないことに留意されたい。

Dozer 6.3よりマッピング定義XMLファイルの解釈にJAXBを利用するようになり、
Dozer 6.5よりJava 11環境での動作のため、 `jaxb-runtime` に依存している。
また、Hibernate ORM 5.4.10も同様に `jaxb-runtime` に依存している。

5.6.0のアプリケーションでは、JBossとJAXBのクラス競合が発生し、JBossへのデプロイに失敗する事象が確認されている。(\*1)

\*1) JBoss EAP 7.2.0で発生することを確認している。

5.6.0のアプリケーションでは、以下のように `jaxb-runtime` を除外することができる。
例では推移的依存関係の排除（ `exclusion` ）で除外しているが、 `provided` スコープの `jaxb-runtime` を定義することでも除外することができる。

.. code-block:: xml

   <dependency>
       <groupId>org.terasoluna.gfw</groupId>
       <artifactId>terasoluna-gfw-recommended-dependencies</artifactId>
       <type>pom</type>
       <exclusions>
           <exclusion>
               <groupId>org.glassfish.jaxb</groupId>
               <artifactId>jaxb-runtime</artifactId>
           </exclusion>
       </exclusions>
   </dependency>
   <dependency>
       <groupId>org.terasoluna.gfw</groupId>
       <artifactId>terasoluna-gfw-jpa-dependencies</artifactId>
       <type>pom</type>
       <exclusions>
           <exclusion>
               <groupId>org.glassfish.jaxb</groupId>
               <artifactId>jaxb-runtime</artifactId>
           </exclusion>
       </exclusions>
   </dependency>

なお、JBossのサーバモジュールから除外することでも回避できると思われるが、
ここでは「各ライブラリの実行環境にJAXBがないことを想定してライブラリの依存関係に追加されている」ことを考慮し、実行環境にある場合はライブラリの依存関係から除外している。

