5.5.1から5.6.0への移行ガイド
=====================================

.. only:: html

 .. contents:: 目次
    :depth: 2
    :local:

5.6.0での主な変更点
--------------------

5.6.0での主な変更点は以下の通りです。


* spring-boot-dependenciesを2.2.0へ更新
* Spring Frameworkを5.2.0へ更新
* Spring Securityを5.2.0へ更新
* MyBatisを3.5.Xへ更新
* Hibernate ORMを5.X.Xへ更新
* Hibernate Validatorを6.X.Xへ更新
* Dozerを6.X.Xへ更新
* 共通ライブラリの仕様を一部変更
* ブランクプロジェクトの変更

.. migration_overview_5.6.0_spring_boot:
.. migration_overview_5.6.0_java_support
.. migration_overview_5.6.0_spring_fw:
.. migration_overview_5.6.0_spring_security:
.. migration_overview_5.6.0_mybatis:
.. migration_overview_5.6.0_hibernate:
.. migration_overview_5.6.0_hibernate_validator:
.. migration_overview_5.6.0_dozer:
.. migration_overview_5.6.0_gfw_function:
.. migration_overview_5.6.0_blank:



.. _migration_overview_5.6.0_spring_boot:

spring-boot-dependenciesを2.2.0へ更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.6.0から、spring-boot-dependencies 2.2.0.RELEASEへ更新しました。

.. _migration_overview_5.6.0_spring_fw:

Spring Frameworkを5.2.0へ更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.6.0から、Spring Framework 5.2.0.RELEASEへ更新しました。


.. _migration_overview_5.6.0_spring_security:

Spring Securityを5.2.0へ更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.6.0から、Spring Security 5.2.0.RELEASEへ更新しました。


.. _migration_overview_5.6.0_mybatis:

MyBatisを3.5.Xへ更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.6.0から、MyBatis 3.5.Xへ更新しました。この更新にあわせて、MyBatis Springを2.0.Xへ更新しました。


.. _migration_overview_5.6.0_hibernate:

Hibernate ORMを5.X.Xへ更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.6.0から、Hibernate ORM 5.X.Xへ更新しました。


.. _migration_overview_5.6.0_hibernate_validator:

Hibernate Validatorを6.0.Xへ更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.6.0から、Hibernate Validator 6.0.Xへ更新しました。


.. _migration_overview_5.6.0_dozer:

Dozerを6.X.Xへ更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.6.0から、Dozer 6.X.Xへ更新しました。


.. _migration_overview_5.6.0_gfw_function:

共通ライブラリの仕様を一部変更
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.6.0から、共通ライブラリの一部仕様の変更と機能の追加を行いました。

* [\ `#XXX <https://github.com/terasolunaorg/terasoluna-gfw/issues/XXX>`_\] XXX
* [\ `#947 <https://github.com/terasolunaorg/terasoluna-gfw/issues/947>`_\] Remove log4jdbc-remix


.. _migration_overview_5.6.0_blank:

ブランクプロジェクトの変更
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.6.0から、ブランクプロジェクトの一部設定ファイルを変更しました。

* [\ `single#XXX <https://github.com/terasolunaorg/terasoluna-gfw-web-blank/issues/XXX>`_\ ]
  [\ `multi#XXX <https://github.com/terasolunaorg/terasoluna-gfw-web-multi-blank/issues/XXX>`_\ ] XXX
* [\ `single#417 <https://github.com/terasolunaorg/terasoluna-gfw-web-blank/issues/417>`_\ ]
  [\ `multi#469 <https://github.com/terasolunaorg/terasoluna-gfw-web-multi-blank/issues/469>`_\ ] Reflect: Remove log4jdbc-remix


5.5.1から5.6.0への移行手順
--------------------------------------------------------------------------------

移行手順は、以下の通りです。

 .. note:: **凡例**

    | **Required** : 手順の適用は必須
    | **Required by case** : 手順の適用は条件付きで必須
    | **Optional** : 手順の適用を推奨 (必要に応じて手順の適用を実施)
    | **-** : 手順の適用は必要なし

**[全般]**

.. tabularcolumns:: |p{0.10\linewidth}|p{0.30\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 10 45 15 15 15

    * - ステップ
      - 手順
      - MavenMultiple Projects
      - MavenSingle Project
      - EclipseWTP Project
    * - 1.
      - 依存ライブラリを更新
      - **Required**
      - **Required**
      - **Required**


**[共通ライブラリ]**

.. tabularcolumns:: |p{0.10\linewidth}|p{0.30\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 10 45 15 15 15

    * - ステップ
      - 手順
      - MavenMultiple Projects
      - MavenSingle Project
      - EclipseWTP Project
    * - X.
      - JavaMailへの依存関係を共通ライブラリで管理することに伴う修正
      - **Required by case**
      - **Required by case**
      - **Required by case**


**[Blank project]**

.. tabularcolumns:: |p{0.10\linewidth}|p{0.30\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 10 45 15 15 15

    * - ステップ
      - 手順
      - MavenMultiple Projects
      - MavenSingle Project
      - EclipseWTP Project
    * - X.
      - log4jdbc-remixのサポートを終了したことに伴う修正
      - **Required**
      - **Required**
      - **Required**


**[Spring Framework]**

.. tabularcolumns:: |p{0.10\linewidth}|p{0.30\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 10 45 15 15 15

    * - ステップ
      - 手順
      - MavenMultiple Projects
      - MavenSingle Project
      - EclipseWTP Project
    * - X.
      - Spring Data 2.2 で非推奨APIが削除されたことに伴う修正
      - **Required by case**
      - **Required by case**
      - **Required by case**
    * - X.
      - セキュリティヘッダが上書き（追加）される問題が修正されたことに伴う対応
      - **Required by case**
      - **Required by case**
      - **Required by case**


**[Spring Security]**

.. tabularcolumns:: |p{0.10\linewidth}|p{0.30\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 10 45 15 15 15

    * - ステップ
      - 手順
      - MavenMultiple Projects
      - MavenSingle Project
      - EclipseWTP Project
    * - X.
      - イベントリスナクラスを格納するパッケージの明示に伴う修正
      - **Optional**
      - **Optional**
      - **Optional**
    * - X.
      - @EventListenerが処理する認証イベントの指定方法の変更に伴う修正
      - **Optional**
      - **Optional**
      - **Optional**


[Step 1] 依存ライブラリを更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
TERASOLUNA Server Framework for Java (5.x)の共通ライブラリと依存ライブラリを更新してください。
以下に、この手順により更新される代表的な依存ライブラリを示します。

.. tabularcolumns:: |p{0.35\linewidth}|p{0.25\linewidth}|p{0.25\linewidth}|p{0.15\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 35 25 25 15

    * - ライブラリ名
      - 更新前バージョン
      - 更新後バージョン
      - 備考
    * - TERASOLUNA Server Framework for Java (5.x) Common Library
      - 5.5.1.RELEASE
      - **5.6.0.RELEASE**
      -
    * - Spring Framework
      - 5.1.4.RELEASE
      - **5.2.0.RELEASE**
      -
    * - Spring Data
      - 2.1.4.RELEASE
      - **2.X.X.RELEASE**
      -
    * - Spring Security
      - 5.1.3.RELEASE
      - **5.2.0.RELEASE**
      -
    * - Spring Security OAuth2
      - 2.2.4.RELEASE
      - **2.X.X.RELEASE**
      -
    * - MyBatis3
      - 3.5.0
      - **3.5.X**
      -
    * - MyBatis Spring
      - 2.0.0
      - **2.0.X**
      -
    * - Hibernate ORM
      - 5.3.7.Final
      - **5.X.X.Final**
      -
    * - Hibernate Validator
      - 6.0.14.Final
      - **6.0.X.Final**
      -
    * - Jackson
      - 2.9.8
      - **2.X.X**
      -
    * - Dozer
      - 6.4.1
      - **6.X.X**
      -
    * - Joda Time
      - 2.10.1
      - **2.X.X**
      -
    * - Apache HttpClient
      - 4.5.6
      - **4.X.X**
      -
    * - Guava
      - 27.0.1-jre
      - **X.X.X**
      -
    * - Lombok
      - 1.18.4
      - **1.X.X**
      -

**[手順が必要なケース]**

この手順の適用は必須です。


[Step 1-1] Maven Multiple Projectsを利用している場合
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

この更新手順は、`mvn archetype <https://github.com/terasolunaorg/terasoluna-gfw-web-multi-blank>`__
を使用して作成したプロジェクト向けです。

親プロジェクトのpomファイルの ``version`` を ``5.6.0.RELEASE`` に修正してください。

* (``$YOUR_MULTIPLE_PROJECT_ROOT/pom.xml``)

.. code-block:: xml

    <!-- omitted -->
    <parent>
        <groupId>org.terasoluna.gfw</groupId>
        <artifactId>terasoluna-gfw-parent</artifactId>
        <version>5.6.0.RELEASE</version>                    <!-- ### 修正箇所 ### -->
    </parent>
    <!-- omitted -->


[Step 1-2] Maven Single Projectを利用している場合
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

この更新手順は、`mvn archetype <https://github.com/terasolunaorg/terasoluna-gfw-web-blank>`__
を使用して作成したプロジェクト、又は `release site <https://github.com/terasolunaorg/terasoluna-gfw-web-blank/releases/>`_
からダウンロードしたプロジェクト向けです。

プロジェクトのpomファイルの ``version`` を ``5.6.0.RELEASE`` にしてください。

*  (``$YOUR_SINGLE_PROJECT/pom.xml``)

.. code-block:: xml

    <!-- omitted -->
    <parent>
        <groupId>org.terasoluna.gfw</groupId>
        <artifactId>terasoluna-gfw-parent</artifactId>
        <version>5.6.0.RELEASE</version>                    <!-- ### 修正箇所 ### -->
    </parent>
    <!-- omitted -->


[Step X] log4jdbc-remixのサポートを終了したことに伴う修正
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

5.6.0よりlog4jdbc-remixのサポートを終了し、ブランクプロジェクトから設定を削除し、開発ガイドラインから解説を削除いたしました。
log4jdbc-remixは主にデバッグ向けのサポート機能であり、主に開発生産性に影響します。

サポート終了の理由は、MyBatis 3.5.1よりJDBC 4.2に準拠したJDBCが必須となったことによるものです。
これより古いバージョンに準拠したJDBCを利用した場合、メソッドシグネチャ不整合による実行時エラーが発生する可能性があります。
log4jdbc-remixはJDBC 4.2に準拠しておらず、また既にメンテナンスが終了しているとみられ準拠する見込みがないことから、サポートを終了することといたしました。

| このサポート終了に伴い、5.6.0のブランクプロジェクトではO/R Mapperのログ出力設定の見直しを行いました。
| ブランクプロジェクトで出力していたlog4jdbc-remixのログとO/R Mapperのログの対応は以下の通りです。

.. tabularcolumns:: |p{0.25\linewidth}|p{0.15\linewidth}|p{0.15\linewidth}|p{0.15\linewidth}|p{0.30\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 25 15 15 15 30

    * - ログ内容
      - log4jdbc-remix
      - MyBatis 3
      - JPA（Hibernate）
      - 備考
    * - 発行したSQL
      - DEBUG(*)
      - DEBUG(*)
      - DEBUG+TRACE
      - MyBatis 3およびJPA（Hibernate）ではPrepared StatementとParameterを別々のログとして出力
    * - 処理されたレコード件数
      - なし
      - DEBUG(*)
      - なし
      - MyBatis 3のみ
    * - SELECTされたレコード内容
      - INFO(*)
      - TRACE
      - TRACE
      - 

(*)は5.5.1のブランクプロジェクトで出力されていたログ

**[手順が必要なケース]**

この手順の適用は必須です。

**[修正方法]**

アプリケーションからlog4jdbc-remixの設定を排除するため、以下を実施してください。

1. `log4jdbc.properties` を削除してください。

2. `[projectName]-env.xml` からlog4jdbcの設定を削除し、Bean IDを変更してください。

    .. code-block:: xml

        <!-- ### 削除箇所 ### -->
        <bean id="realDataSource"
        <!-- ### 削除箇所 終了 ### -->
        <!-- ### 追加箇所 ### -->
        <bean id="dataSource"
        <!-- ### 追加箇所 終了 ### -->
            class="org.apache.commons.dbcp2.BasicDataSource" destroy-method="close">
            <property name="driverClassName" value="${database.driverClassName}" />
            <property name="url" value="${database.url}" />
            <property name="username" value="${database.username}" />
            <property name="password" value="${database.password}" />
            <property name="defaultAutoCommit" value="false" />
            <property name="maxTotal" value="${cp.maxActive}" />
            <property name="maxIdle" value="${cp.maxIdle}" />
            <property name="minIdle" value="${cp.minIdle}" />
            <property name="maxWaitMillis" value="${cp.maxWait}" />
        </bean>

        <!-- ### 削除箇所 開始 ### -->
        <bean id="dataSource" class="net.sf.log4jdbc.Log4jdbcProxyDataSource">
            <constructor-arg index="0" ref="realDataSource" />
        </bean>
        <!-- ### 削除箇所 終了 ### -->

3. `logback.xml` からlog4jdbc-remixのログ出力設定を削除してください。

    .. code-block:: xml

        <!-- ### 削除箇所 開始 ### -->
        <logger name="jdbc.sqltiming">
            <level value="debug" />
        </logger>

        <!-- only for development -->
        <logger name="jdbc.resultsettable">
            <level value="debug" />
        </logger>
        <!-- ### 削除箇所 終了 ### -->


| log4jdbc-remixを代替するため、任意で `logback.xml` にO/R Mapperのログ出力設定を追加してください。
| なお、本番環境向けにはログレベルをINFOレベル以上に変更することを推奨します。

1. MyBatis 3を利用している場合

    .. code-block:: xml

        <!-- Application Loggers -->
        <logger name="xxxxxx.yyyyyy.zzzzzz">
            <level value="debug" />
        </logger>

        <!-- ### 追加箇所 開始 ### -->
        <logger name="xxxxxx.yyyyyy.zzzzzz.domain.repository">
            <level value="trace" />
        </logger>
        <!-- ### 追加箇所 終了 ### -->

    `xxxxxx.yyyyyy.zzzzz` にはプロジェクトのグループIDが入ります。

2. JPA（Hibernate）を利用している場合

    .. code-block:: xml

        <!-- ### 追加箇所 開始 ### -->
        <logger name="org.hibernate.SQL" additivity="true">
            <level value="debug" />
        </logger>
        <logger name="org.hibernate.type">
            <level value="trace" />
        </logger>
        <!-- ### 追加箇所 終了 ### -->

3. 共通ライブラリで提供するDateFactoryやSequencerを利用している場合

    .. code-block:: xml

        <!-- ### 追加箇所 開始 ### -->
        <logger name="org.springframework.jdbc.core.JdbcTemplate">
            <level value="trace" />
        </logger>
        <!-- ### 追加箇所 終了 ### -->


[Step X] Spring Data 2.2 で非推奨APIが削除されたことに伴う修正
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Spring Data 2.2より、ページネーションに関わるクラスから非推奨APIが削除されました。

なお、TERASOLUNA Server Framework for Javaのガイドラインでは利用していませんが、ページネーションに関わるクラス以外からも、従来非推奨であったクラスやAPIが削除されています。

詳細は、\ `DATACMNS-1496 <https://jira.spring.io/browse/DATACMNS-1496>`_\及びspring-data-commonsプロジェクトの\ `commit <https://github.com/spring-projects/spring-data-commons/commit/0bf160eb971819ea64bed92c5bc1fa323fd5f2b7>`_\を参照してください。

**[手順が必要なケース]**

以下の例のように、削除されたAPIを利用している場合は対応が必要です。

* 5.5.1の開発ガイドライン \ `4.4.3.1. PageableHandlerMethodArgumentResolver のプロパティ値について <http://terasolunaorg.github.io/guideline/5.5.1.RELEASE/ja/ArchitectureInDetail/WebApplicationDetail/Pagination.html#pageablehandlermethodargumentresolver>`_\に従い、 `fallbackPageable` や `fallbackSort` プロパティでパラメータの初期値を指定している場合
* 独自に `PageRequest` や `Sort` クラスのコンストラクタを使用している場合

**[修正方法]**

5.6.0の開発ガイドライン \ `4.4.3.1. PageableHandlerMethodArgumentResolver のプロパティ値について <http://terasolunaorg.github.io/guideline/5.6.0.RELEASE/ja/ArchitectureInDetail/WebApplicationDetail/Pagination.html#pageablehandlermethodargumentresolver>`_\を参考に、factory-methodを利用してstaticな `PageRequest#of` や `Sort#by` メソッドによりBeanを生成するように変更します。

独自に `PageRequest` や `Sort` クラスのコンストラクタを使用している場合も同様です。


[Step X] セキュリティヘッダが上書き（追加）される問題が修正されたことに伴う対応
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Spring Security 5.2.1より、ControllerやViewで書き込まれたヘッダが、Spring Securityによって上書き（追加）されないよう変更されました。なお、Cache-Controlヘッダは従来から上書き（追加）されないよう実装されており、今回の変更はCache-Controlヘッダ以外に影響します。

従来はController等とSpring Securityで書き込むヘッダが重複している場合、ブラウザによってどちらか、もしくは両方が有効になっていました。
現バージョンより重複しなくなったため、ブラウザによってはヘッダ重複時から挙動が変わる可能性があります。

[手順が必要なケース]

Spring Securityがサポートするセキュリティヘッダ（Cache-Controlヘッダ以外）で以下の条件をすべて満たす場合、修正が必要です。

* Spring Securityによるヘッダ書き込みを有効にしている
* ControllerやView等で独自に同じヘッダを書き込んでいる
* 従来のバージョンでは、ブラウザでの挙動としてSpring Securityで書き込まれたヘッダが有効となっていた

[修正方法]

ControllerやView等で独自に同じヘッダを書き込んでいるコードを削除してください。


[Step X] イベントリスナクラスを格納するパッケージの明示に伴う修正
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

開発ガイドラインの\ `9.2.2.6.3. イベントリスナの作成 <http://terasolunaorg.github.io/guideline/5.6.0.RELEASE/ja/Security/Authentication.html#springsecurityauthenticationeventlistener>`_\にて、イベントリスナクラスを格納するパッケージを明示するように変更を行いました。

**[手順が必要なケース]**

この手順の適用は任意です。イベントリスナクラスを実装・利用している場合、必要に応じて修正を行ってください。

**[修正方法]**

開発ガイドラインの\ `9.2.2.6.3. イベントリスナの作成 <http://terasolunaorg.github.io/guideline/5.6.0.RELEASE/ja/Security/Authentication.html#springsecurityauthenticationeventlistener>`_\を参考に、イベントリスナクラスを格納するパッケージを見直してください。

なお、イベントリスナクラスを格納するパッケージの変更に当たっては、従来、コンポーネントスキャン機能を利用せずbean定義していた場合、bean定義ファイルからの削除や `@Component` アノテーションの付与が必要になるためご注意ください。


[Step X] JavaMailへの依存関係を共通ライブラリで管理することに伴う修正
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Spring Boot 2.2からJavaMailの依存関係が削除されたため、JavaMailへの依存関係を共通ライブラリで管理するように変更を行いました。

上記に当たり、TERASOLUNA Server Framework for Javaの本バージョンでは\ `Spring Boot <https://docs.spring.io/spring-boot/docs/2.2.4.RELEASE/reference/htmlsingle/#appendix-dependency-versions>`_\ でサポートされる
`javax.activation:javax.activation-api` とバージョンを揃えるため、JavaMailから `javax.activation:activation` への依存関係を排除し、
別途共通ライブラリで管理するようになった `com.sun.activation:javax.activation` への依存関係を追加するよう変更しました。

JavaMailから `javax.activation:activation` への依存関係を排除したため、本手順による移行を行わない場合、必要なクラスが不足し実行時エラーとなる点にご注意ください。

**[手順が必要なケース]**

以下の全てに当てはまる場合は対応が必要です。

* JavaMailを利用している場合
* アプリケーションサーバがJavaBeans Activation Frameworkのライブラリを持たない場合

**[修正方法]**

アプリケーションに追加する場合は、JavaBeans Activation Frameworkを依存関係に追加します。

* pom.xml

.. code-block:: xml

    <dependencies>
        <dependency>
            <groupId>com.sun.mail</groupId>
            <artifactId>javax.mail</artifactId>
        </dependency>
        <!-- ### 追加箇所 開始 ### -->
        <dependency>
            <groupId>com.sun.activation</groupId>
            <artifactId>javax.activation</artifactId>
            <scope>runtime</scope>
        </dependency>
        <!-- ### 追加箇所 終了 ### -->

        <!-- omitted -->

    </dependencies>


[Step X] @EventListenerが処理する認証イベントの指定方法の変更に伴う修正
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

開発ガイドラインの\ `9.2.2.6.3. イベントリスナの作成 <http://terasolunaorg.github.io/guideline/5.6.0.RELEASE/ja/Security/Authentication.html#springsecurityauthenticationeventlistener>`_\にて、認証イベントの指定方法が改善されました。

従来、 `@EventListener` が処理する認証イベントは引数で指定していましたが、 `@ExceptionHandler` が処理する例外クラスの指定方法と合わせ、属性値で指定するように変更を行いました。

**[手順が必要なケース]**

この手順の適用は任意です。以下のケースに当てはまる場合、必要に応じて修正を行ってください。

* イベントリスナについて、開発ガイドラインに準拠した実装を行っている。

なお、属性値で指定する場合、複数のイベントを一つのイベントリスナで処理することが可能になります。
これにより、同一の処理内容にも関わらず、イベントごとに複数のイベントリスナを実装していた場合、一つのイベントリスナで実装することが可能になります。

**[修正方法]**

以下の例を参考に `@EventListener` アノテーションの属性値に認証イベントクラスを指定します。

【修正前】

.. code-block:: java

    @EventListener
    public void handleBadCredentials(
        AuthenticationFailureBadCredentialsEvent event) {
        // omitted
    }

【修正後】

.. code-block:: java

    @EventListener(AuthenticationFailureBadCredentialsEvent.class)
    public void handleBadCredentials(
        AuthenticationFailureBadCredentialsEvent event) {
        // omitted
    }

複数のイベントを一つのイベントリスナで処理する場合、以下のように修正します。

引数には、認証イベントの親クラス `AbstractAuthenticationEvent` か `AbstractAuthenticationFailureEvent` を指定します。

【修正前】

.. code-block:: java

    @EventListener
    public void handleBadCredentials(
        AuthenticationFailureBadCredentialsEvent event) {
        // omitted
    }

    @EventListener
    public void handleDisabled(
        AuthenticationFailureDisabledEvent event) {
        // omitted
    }

【修正後】

.. code-block:: java

    @EventListener({AuthenticationFailureBadCredentialsEvent.class, AuthenticationFailureDisabledEvent.class})
    public void handleAuthenticationFailureEvents(
        AbstractAuthenticationFailureEvent event) {
        // omitted
    }

**[備考]**

開発ガイドラインでは取り上げていませんが、認証イベント以外のイベントも `@EventListener` アノテーションの属性値に指定することが可能です。

ただし、アノテーションの属性値にはクラスリテラルのみ指定可能なため、ジェネリクスを指定することができません。
イベントオブジェクトにジェネリクスを利用する場合、今まで通りメソッド引数のみで指定してください。


