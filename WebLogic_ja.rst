WebLogic 12cを利用する際の注意点
********************************************************************************

.. list-table:: 確認環境のバージョン情報
    :widths: 12 12 12 12 12 14 14 12
    :header-rows: 1

    * - terasoluan-gfw
      - OS
      - Java
      - WebLogic
      - RDBMS
      - Browser
      - Mail Server
      - Message Queue
    * - 5.6.0.RELEASE
      - Red Hat Enterprise Linux 7.6
      - OracleJDK 8u231
      - WebLogic 12.2.1.4
      - Oracle 19.3.0.0.0
      - Firefox ESR 68 (68.2.0esr)
      - Postfix 3.4.7 + Dovecot 2.3.7
      - ActiveMQ 5.15.11

weblogic.xmlの追加
================================================================================

Web アプリケーションの\ ``WEB-INF``\ ディレクトリ内のクラス（ライブラリ）を、WebLogicの\ ``lib``\ディレクトリ内のクラス（ライブラリ）より優先してロードする
----------------------------------------------------------------------------------------------------------------------------------------------------------------

| WebLogicには、WebLogicの\ ``lib``\ディレクトリにクラスが格納されており、Webアプリケーションのクラスと競合して例外がスローされる場合がある。
| Web アプリケーションの\ ``WEB-INF``\ ディレクトリ内のクラスを、WebLogicの\ ``lib``\ディレクトリ内のクラスより優先してロードするためには、以下のいずれかの設定を行なう。

* \ ``prefer-application-packages``\を使用する方法

  | \ ``prefer-application-packages``\で指定したパッケージは、常にWeb アプリケーションの\ ``WEB-INF``\ ディレクトリ内からロードされる。
  | この設定を行うことで5.5.1以降および5.4.2のアプリケーションが正常に動作することを確認している。

  `projectName-web/src/main/webapp/WEB-INF/weblogic.xml`

  .. code-block:: xml

      <container-descriptor>
          <prefer-application-packages>
              <package-name>org.hibernate.validator.*</package-name><!-- (1) -->
              <package-name>javax.validation.*</package-name><!-- (2) -->
              <package-name>com.fasterxml.jackson.*</package-name><!-- (3) -->
              <package-name>org.joda.*</package-name><!-- (4) -->
              <package-name>org.slf4j.*</package-name><!-- (5) -->
              <package-name>org.apache.xmlbeans.*</package-name><!-- (6) -->
          </prefer-application-packages>        
      </container-descriptor>

  .. tabularcolumns:: |p{0.10\linewidth}|p{0.80\linewidth}|
  .. list-table::
     :header-rows: 1
     :widths: 10 80


     * - 項番
       - 説明
     * - | (1)
       - | Hibernate Validatorが正常に動作しないため、当該パッケージの優先度を変更する。
     * - | (2)
       - | Bean Validationのバージョンが競合しエラーが発生する場合があるため、当該パッケージの優先度を変更する。
     * - | (3)
       - | Jacksonが正常に動作しないため、当該パッケージの優先度を変更する。
     * - | (4)
       - | Joda Timeが正常に動作しないため、当該パッケージの優先度を変更する。
     * - | (5)
       - | アプリケーションログが正常に出力されないため、SLF4Jのパッケージの優先度を変更する。
     * - | (6)
       - | Apache POIを利用する場合、XMLBeansのバージョンが競合しエラーが発生する場合があるため、当該パッケージの優先度を変更する。（5.5.x以前では変更しなくてもエラーは発生しない）

* \ ``prefer-web-inf-classes``\を使用する方法

  | \ ``prefer-web-inf-classes``\に\ ``true``\を指定すると、Web アプリケーションの\ ``WEB-INF``\ ディレクトリ内のクラスがWebLogicの\ ``lib``\ディレクトリ内のクラスより優先してロードされる。
  | この設定を行うことで5.4.2のアプリケーションが正常に動作することを確認している。
  | 5.5.1以降のアプリケーションでは、Bean Validation 2.0の読み込みに失敗しアプリケーションが起動できないことが確認されている。

  `projectName-web/src/main/webapp/WEB-INF/weblogic.xml`

  .. code-block:: xml

      <container-descriptor>
          <prefer-web-inf-classes>true</prefer-web-inf-classes>
      </container-descriptor>

  .. note::

     \ ``prefer-web-inf-classes``\を\ ``true``\に設定した場合、WebLogicの\ ``<DOMAIN_HOME>/bin/setDomainEnv.sh``\ の\ ``JAVA_OPTIONS``\ にパラメータ\ ``-DANTLR_USE_DIRECT_CLASS_LOADING=true``\ の追加が必要である。
     \ ``prefer-web-inf-classes``\を\ ``true``\にすると、Webアプリケーションの"antlr.jar"が優先され、Webアプリケーションのデプロイ時に\ ``java.lang.ClassCastException: antlr.CommonToken cannot be cast to antlr.Token``\ という例外がスローされる可能性がある。Webアプリケーションのデプロイには、WebLogicの"antlr.jar"が利用されなければならないためである。

      `<DOMAIN_HOME>/bin/setDomainEnv.sh`

      変更前

      .. code-block:: sh

          JAVA_OPTIONS="${JAVA_OPTIONS}"
          export JAVA_OPTIONS

      変更後

      .. code-block:: sh

          JAVA_OPTIONS="${JAVA_OPTIONS} -DANTLR_USE_DIRECT_CLASS_LOADING=true"
          export JAVA_OPTIONS

URL 書き換えを無効にする
----------------------------------------------------------------------------------------------------------------------------------------------------------------

URL 書き換えを無効にする。これによって、セッション ID が URL にエンコーディングされ、クッキーがブラウザで無効の場合にセッション トラッキングが実行さないようにする。
デフォルトは\ ``true``\ である。(\ ``jsessionId``\ をブラウザのURLに出力しないため。)

`projectName-web/src/main/webapp/WEB-INF/weblogic.xml`

.. code-block:: xml

    <session-descriptor>
        <url-rewriting-enabled>false</url-rewriting-enabled>
    </session-descriptor>


BASIC認証
================================================================================

WebLogicはデフォルトの状態では、リクエストにAuthorizationヘッダが付いていると、WebLogicのBASIC認証機能が作動してしまう。そのため、Webアプリケーション側でBASIC認証を設定する必要がある場合は、WLSTコンソールからWebLogicのセキュリティ設定を変更してBASIC認証をオフに設定する必要がある。

WLSTコンソールの起動

.. code-block:: none

    $ source <WL_HOME>/server/bin/setWLSEnv.sh
    $ java weblogic.WLST

WLSTコマンドを実行して、BASIC認証をオフに設定

.. code-block:: none

    wls:/offline> connect('<ユーザー名>', '<パスワード>', 't3://<管理ホスト>:<管理ポート>')
    wls:/<ドメイン名>/serverConfig/> edit()
    wls:/<ドメイン名>/edit/> startEdit()
    wls:/<ドメイン名>/edit/ !> cd('/SecurityConfiguration/mydomain')
    wls:/<ドメイン名>/edit/SecurityConfiguration/mydomain !> cmo.setEnforceValidBasicAuthCredentials(false)
    wls:/<ドメイン名>/edit/SecurityConfiguration/mydomain !> save()
    wls:/<ドメイン名>/edit/SecurityConfiguration/mydomain !> validate()
    wls:/<ドメイン名>/edit/SecurityConfiguration/mydomain !> showChanges()
    wls:/<ドメイン名>/edit/SecurityConfiguration/mydomain !> activate()
    wls:/<ドメイン名>/edit/SecurityConfiguration/mydomain> exit()


Java Required Files(JRF)について
================================================================================

TERASOLUNA Server Frameworkでは、JRFを有効にしていない状態のWebLogicで検証している。（Oracle Fusion Middleware InfrastructureやOracle JdeveloperをインストールしないでOracle WebLogic Serverのみをインストールする。）

.. note::

   JRFライブラリをロードすると、Webアプリケーションのデプロイ時に\ ``java.lang.ClassNotFoundException: org.apache.xpath.XPath at weblogic.utils.classloaders.GenericClassLoader.findLocalClass(GenericClassLoader.java:357)``\ という例外がスローされる可能性がある。


SOAPクライアントのタイムアウトの設定について
================================================================================

WebLogicでSOAPクライアントのタイムアウトを設定するには\ ``JaxWsPortProxyFactoryBean``\のカスタムプロパティに対して\ ``value-type``\属性で\ ``Integer``\型を指定する必要がある。プロパティに\ ``value-type``\属性を指定しなかった場合、WebLogicのJAX-WS実装ライブラリが\ ``String``\型から\ ``Integer``\型へのキャストを試みて失敗し、\ ``org.springframework.remoting.RemoteAccessException``\が発生する。

実装方法については開発ガイドラインの `タイムアウトの設定 <http://terasolunaorg.github.io/guideline/5.4.1.RELEASE/ja/ArchitectureInDetail/WebServiceDetail/SOAP.html#id14>`_ を参照されたい。


JPAのログ出力について
================================================================================

\ `5.5.1から5.6.0への移行ガイド <https://github.com/terasolunaorg/terasoluna-gfw/wiki/Migration-Guide-5.6.0_ja>`_\ のSTEP「log4jdbc-remixのサポートを終了したことに伴う修正」にて
JPA（Hibernate）のログ出力設定について解説しているが、WebLogicではJPAプロバイダとしてWebLogicに含まれるJPA実装が利用されるため、アプリケーションの `logback.xml` で設定してもログが出力されないことが確認されている。

「Oracle® Fusion Middleware Oracle WebLogic Server JDBCデータ・ソースの管理」の \ `20 WebLogic JDBCリソースのモニタリング <https://docs.oracle.com/cd/E92951_01/wls/JDBCA/monitor.htm>`_\ 等を参考に、
WebLogicの機能を利用してSQLをログ出力することを検討されたい。

なお、アプリケーションでSQLをログ出力したい場合は以下の方法が考えられるが、いずれも各開発プロジェクトでテストを実施し、品質を確保されたい。

* 5.6.0からサポート対象外となったlog4jdbc-remixを利用する

    利用するJDBCのバージョンやJPAプロバイダの実装により実行時エラーが発生する可能性があることに留意されたい。

* log4jdbc-remixのようにデータソースBeanをプロキシするような実装を行う

    実装方法の解説は省略する。


JAXBのクラス競合への対応
================================================================================

| 5.5.1で利用しているDozer 6.4.1、および5.6.0で利用しているDozer 6.5.0およびHibernate ORM 5.4.10についての注意点である。
| 事象が確認されているため記載するが、アプリケーションの実装や実行環境により必ず発生するとは限らないことに留意されたい。

Dozer 6.3よりマッピング定義XMLファイルの解釈にJAXBを利用するようになったため、 `jaxb-api` に依存している。
Dozer 6.5よりJava 11環境での動作のため、 `jaxb-api` の代わりに `jaxb-runtime` に依存している。
また、Hibernate ORM 5.4.10も同様に `jaxb-runtime` に依存している。

5.5.1のアプリケーションでは、Java 8環境においてはJDKとJAXBのクラス競合が発生し、WebLogicへのデプロイに失敗する事象が確認されている。(\*1)
5.6.0のアプリケーションでは、クラス競合は確認されていないが、実装方法によってはクラス競合が発生する可能性があることに留意されたい。

\*1) WebLogic 12.2.1.3とOracleJDK 8u172の組み合わせで発生することを確認している。

5.5.1のアプリケーションでは、以下のように `jaxb-api` を依存関係から除外することで回避できる。

.. code-block:: xml

   <dependency>
       <groupId>org.terasoluna.gfw</groupId>
       <artifactId>terasoluna-gfw-recommended-dependencies</artifactId>
       <type>pom</type>
       <exclusions>
           <exclusion>
               <groupId>javax.xml.bind</groupId>
               <artifactId>jaxb-api</artifactId>
           </exclusion>
       </exclusions>
   </dependency>

5.6.0のアプリケーションでクラス競合が発生する場合、同様に以下のように `jaxb-runtime` を除外することができる。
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

なお、WebLogicは12.2.1.4の時点で、正式にJava 11に対応していないことに留意されたい。

