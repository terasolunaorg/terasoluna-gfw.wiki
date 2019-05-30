5.4.1から5.4.2への移行ガイド
=====================================

.. only:: html

 .. contents:: 目次
    :depth: 2
    :local:

5.4.2での主な変更点
--------------------

5.4.2での主な変更点は以下の通りです。


* Spring Frameworkを4.3.23へ更新
* Spring Securityを4.2.12へ更新
* Spring IO PlatformをBrussels-SR17へ更新
* MyBatisを3.4.6へ更新
* 共通ライブラリの仕様を一部変更
* ブランクプロジェクトの変更

.. migration_overview_5.4.2_spring_io:
.. migration_overview_5.4.2_spring_fw:
.. migration_overview_5.4.2_spring_security:
.. migration_overview_5.4.2_mybatis:
.. migration_overview_5.4.2_mybatis:
.. migration_overview_5.4.2_hibernate:
.. migration_overview_5.4.2_gfw_function:
.. migration_overview_5.4.2_blank:



.. _migration_overview_5.4.2_spring_io:

Spring IO PlatformをBrussels-SR17へ更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.4.2から、Spring IO PlatformをBrussels-SR17へ更新しました。

 .. note::

    Spring IO Platform Brussels-SR17では、Tomcatに関連するライブラリはバージョン8.5.39が使用されますが、共通ライブラリでは\ `Tomcat8.5.39で発生したバグ <https://github.com/spring-projects/spring-boot/issues/16486>`_\を回避するため独自にバージョン管理を行いバージョン8.5.40を使用します。


.. _migration_overview_5.4.2_spring_fw:

Spring Frameworkを4.3.23へ更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.4.2から、Spring Framework 4.3.23.RELEASEへ更新しました。


.. _migration_overview_5.4.2_spring_security:

Spring Securityを4.2.12へ更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.4.2から、Spring Security 4.2.12.RELEASEへ更新しました。


.. _migration_overview_5.4.2_mybatis:

MyBatisを3.4.6へ更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.4.2から、MyBatis 3.4.6へ更新しました。この更新にあわせて、MyBatis Springを1.3.2へ更新しました。


.. _migration_overview_5.4.2_gfw_function:

共通ライブラリの仕様を一部変更
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.4.2から、共通ライブラリの一部仕様の変更と機能の追加を行いました。

* [\ `#11 <https://github.com/terasolunaorg/terasoluna-gfw/issues/11>`_\] SimpleI18nCodeList is not reloadble

* [\ `#736 <https://github.com/terasolunaorg/terasoluna-gfw/issues/736>`_\ ] Fix inappropriate dependency on terasoluna-gfw-jodatime

* [\ `#761 <https://github.com/terasolunaorg/terasoluna-gfw/issues/761>`_\ ] Suggest to add constraint annotation that validate a byte size range

* [\ `#877 <https://github.com/terasolunaorg/terasoluna-gfw/issues/877>`_\ ] @ExistInCodeList support Number for NumberRangeCodeList

* [\ `#896 <https://github.com/terasolunaorg/terasoluna-gfw/issues/896>`_\ ] Update SpringIOPlatform to Brusseles-SR17

* [\ `#896 <https://github.com/terasolunaorg/terasoluna-gfw/issues/904>`_\ ] Apply MyBatis 3.4.6 and MyBatis-Spring 1.3.2

* [\ `#907 <https://github.com/terasolunaorg/terasoluna-gfw/issues/907>`_\ ] Upgrade to Tomcat 8.5.40

5.4.2から、バグ修正に伴い共通ライブラリの一部仕様を変更しました。

* [\ `#809 <https://github.com/terasolunaorg/terasoluna-gfw/issues/809>`_\ ] JdbcCodeList improperly updates the code list map already registered in request

.. _migration_overview_5.4.2_blank:

ブランクプロジェクトの変更
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.4.2から、ブランクプロジェクトの一部設定ファイルを変更しました。

* [\ `single#312 <https://github.com/terasolunaorg/terasoluna-gfw-web-blank/issues/312>`_\ ]
  [\ `multi#348 <https://github.com/terasolunaorg/terasoluna-gfw-web-multi-blank/issues/348>`_\ ] Improve mvc:exclude-mapping Definition of interceptors in spring-mvc.xml for security

* [\ `single#357 <https://github.com/terasolunaorg/terasoluna-gfw-web-blank/issues/357>`_\ ]
  [\ `multi#457 <https://github.com/terasolunaorg/terasoluna-gfw-web-multi-blank/issues/457>`_\ ] Remove A Definition referring to Sonatype Nexus Snapshots

* [\ `single#396 <https://github.com/terasolunaorg/terasoluna-gfw-web-blank/issues/396>`_\ ]
  [\ `multi#445 <https://github.com/terasolunaorg/terasoluna-gfw-web-multi-blank/issues/445>`_\ ] Update JDBC driver

5.4.1から5.4.2への移行手順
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
    * - 2.
      - `ReloadableCodeList` のイミュータブル対応に伴う `CodeListInterceptor` の仕様変更
      - **Required by case**
      - **Required by case**
      - **Required by case**
    * - 3.
      - TraceLoggingInterceptorでwarnHandlingNanosを設定する方法の修正
      - **Required by case**
      - **Required by case**
      - **Required by case**
    * - 4.
      - 共通ライブラリ使用時に不要な依存性が引き込まれてしまうバグ解消に伴う修正
      - **Required by case**
      - **Required by case**
      - **Required by case**
    * - 5.
      - `terasoluna-gfw-common` に新規コードリスト `SimpleReloadableI18nCodeList` を追加
      - **Optional**
      - **Optional**
      - **Optional**
    * - 6.
      - `@ExistInCodeList` で `Number` 型をサポートするよう改善
      - **Optional**
      - **Optional**
      - **Optional**
    * - 7.
      - 独自カスタマイズした `CodeList` の定義方法の修正
      - **Optional**
      - **Optional**
      - **Optional**
    * - 8.
      - `terasoluna-gfw-validator` に新規制約アノテーション `@ByteSize` を追加
      - **Optional**
      - **Optional**
      - **Optional**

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
    * - 9.
      - HTMLファイルにインターセプターが適用されないことへの対応
      - **Required**
      - **Required**
      - **Required**
    * - 10.
      - JMSに関連するBean定義の記載ファイル変更に伴う修正
      - **Optional**
      - **Optional**
      - **Optional**
    * - 11.
      - JDBCドライバーのバージョンの変更
      - **Optional**
      - **Optional**
      - -
    * - 12.
      - Maven CentralのSNAPSHOTリポジトリの定義の削除
      - **Optional**
      - **Optional**
      - -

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
    * - 13.
      - pom.xmlに設定しているiTextの定義例に不要な除外設定が存在したことへの対応
      - **Required by case**
      - **Required by case**
      - **Required by case**
    * - 14.
      - ページネーションの検索結果をSQLでソートする方法の追加に伴う修正
      - **Optional**
      - **Optional**
      - **Optional**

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
    * - 15.
      - リダイレクトURIのホワイトリストチェックの仕様が変更されたことへの対応
      - **Required by case**
      - **Required by case**
      - **Required by case**
    * - 16.
      - セキュリティヘッダが書き込まれるタイミングが変更されたことに伴う対応
      - **Required by case**
      - **Required by case**
      - **Required by case**
    * - 17.
      - ランダムなソルトを使用する `MessageDigestPasswordEncoder` が追加されたことに伴う修正
      - **Optional**
      - **Optional**
      - **Optional**

**[Hibernate ORM]**

.. tabularcolumns:: |p{0.10\linewidth}|p{0.30\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 10 45 15 15 15

    * - ステップ
      - 手順
      - MavenMultiple Projects
      - MavenSingle Project
      - EclipseWTP Project
    * - 18.
      - Lazy Loadを行う関連Entityの引き継ぎの注意点追加に伴う対応
      - **Optional**
      - **Optional**
      - **Optional**

**[Dozer]**

.. tabularcolumns:: |p{0.10\linewidth}|p{0.30\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 10 45 15 15 15

    * - ステップ
      - 手順
      - MavenMultiple Projects
      - MavenSingle Project
      - EclipseWTP Project
    * - 19.
      - Collection<T>を使用したBean間のマッピングに関する記載の削除に伴う対応
      - **Optional**
      - **Optional**
      - **Optional**

**[Lombok]**

.. tabularcolumns:: |p{0.10\linewidth}|p{0.30\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 10 45 15 15 15

    * - ステップ
      - 手順
      - MavenMultiple Projects
      - MavenSingle Project
      - EclipseWTP Project
    * - 20.
      - @Dataと@NoArgsConstructorの付与順序によってコンパイルエラーが発生する事象への対応
      - **Required by case**
      - **Required by case**
      - **Required by case**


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
      - 5.4.1.RELEASE
      - **5.4.2.RELEASE**
      -
    * - Spring Framework
      - 4.3.14.RELEASE
      - **4.3.23.RELEASE**
      -
    * - Spring Data Commons
      - 1.13.7.RELEASE
      - **1.13.20.RELEASE**
      -
    * - Spring Security
      - 4.2.4.RELEASE
      - **4.2.12.RELEASE**
      -
    * - Spring Security OAuth2
      - 2.0.14.RELEASE
      - **2.0.17.RELEASE**
      -
    * - MyBatis3
      - 3.4.5
      - **3.4.6**
      -
    * - MyBatis Spring
      - 1.3.1
      - **1.3.2**
      -
    * - Hibernate Validator
      - 5.3.5.Final
      - **5.3.6.Final**
      -
    * - Jackson
      - 2.8.10
      - **2.8.11**
      -


**[手順が必要なケース]**

この手順の適用は必須です。


[Step 1-1] Maven Multiple Projectsを利用している場合
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

この更新手順は、`mvn archetype <https://github.com/terasolunaorg/terasoluna-gfw-web-multi-blank>`__
を使用して作成したプロジェクト向けです。

親プロジェクトのpomファイルの ``version`` を ``5.4.2.RELEASE`` に修正してください。

* (``$YOUR_MULTIPLE_PROJECT_ROOT/pom.xml``)

.. code-block:: xml

    <!-- omitted -->
    <parent>
        <groupId>org.terasoluna.gfw</groupId>
        <artifactId>terasoluna-gfw-parent</artifactId>
        <version>5.4.2.RELEASE</version>                    <!-- ### 修正箇所 ### -->
    </parent>
    <!-- omitted -->


[Step 1-2] Maven Single Projectを利用している場合
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

この更新手順は、`mvn archetype <https://github.com/terasolunaorg/terasoluna-gfw-web-blank>`__
を使用して作成したプロジェクト、又は `release site <https://github.com/terasolunaorg/terasoluna-gfw-web-blank/releases/>`_
からダウンロードしたプロジェクト向けです。

プロジェクトのpomファイルの ``version`` を ``5.4.2.RELEASE`` にしてください。

*  (``$YOUR_SINGLE_PROJECT/pom.xml``)

.. code-block:: xml

    <!-- omitted -->
    <parent>
        <groupId>org.terasoluna.gfw</groupId>
        <artifactId>terasoluna-gfw-parent</artifactId>
        <version>5.4.2.RELEASE</version>                    <!-- ### 修正箇所 ### -->
    </parent>
    <!-- omitted -->


[Step 1-3] Eclipse WTP Projectを利用している場合
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

この更新手順は、`release site <https://github.com/terasolunaorg/terasoluna-gfw-web-blank/releases/>`_
からダウンロードしたEclipse WTPプロジェクト向けです。

更新手順は、`Eclipse WTP Project使用時のライブラリ更新 <#eclipse-wtp-project使用時のライブラリ更新>`_ を参照してください。


[Step 2] `ReloadableCodeList` のイミュータブル対応に伴う `CodeListInterceptor` の仕様変更
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

`ReloadableCodeList` （ `JdbcCodeList` 等）の `asMap` メソッドにより `Map` として取得されるコードリストがイミュータブルに変更されました。

従来の `ReloadableCodeList` では、コードリストを取得した後に `refresh` メソッドでコードリストがリロードされると、
既に `asMap` メソッドで取得された `Map` の中身も更新される（イミュータブルでない）という問題がありました。
このため例えば、Controllerで `Map` キーの存在チェックを行った後、実際にキーを指定して値を取得しようとすると `null` が得られるようなケースが発生し得ました。

この変更に伴い、 `CodeListInterceptor` がリクエストスコープにコードリストを登録するタイミングが、Controllerの処理実行前（ `preHandle` メソッド）から処理実行後（ `postHandle` メソッド）に変更されました。
なお、 `postHandle` メソッドはControllerの処理で例外がスローされた場合は実行されない点にご注意ください。（Controllerの処理でTry-Catchされた場合は除きます。）

**今回の改善により、従来の実装では期待通りにコードリストを取得できなくなる場合があります。**

**[手順が必要なケース１]**

`CodeListInterceptor` がリクエストスコープに登録したコードリストをControllerで取得している場合。

**[修正方法]**

Controllerの処理実行時はリクエストスコープからコードリストを取得することができなくなります。
ControllerにコードリストBeanをインジェクションし、 `asMap` メソッドによりコードリストを取得してください。

【修正前】※コード例は一例です。

.. code-block:: java

    @RequestMapping
    public String handle(HttpServletRequest request) {

        Map<String, String> codeListMap = request.getAttribute("CL_SAMPLE");

        // ommited logics
    }

【修正後】

.. code-block:: java

    @Inject
    @Named("CL_SAMPLE")
    CodeList codeList;

    @RequestMapping
    public String handle() {

        Map<String, String> codeListMap = codeList.asMap();

        // ommited logics
    }


**[手順が必要なケース２]**

Controllerの処理で例外がスローされた場合に遷移する画面でコードリストを利用している場合。（Controllerの処理でTry-Catchされた場合は除きます。）

**[修正方法]**

Controllerの処理で例外がスローされた場合はリクエストスコープからコードリストを取得することができなくなります。
JSPでコードリストBeanを参照し、 `asMap` メソッドによりコードリストを取得してください。

【修正前】

.. code-block:: jsp

    <form:select items="${statuses}" path="orderStatus" />

【修正後】

.. code-block:: jsp

    <spring:eval var="statuses" expression="@CL_ORDERSTATUS.asMap()"/>
    <form:select items="${statuses}" path="orderStatus" />


[Step 3] TraceLoggingInterceptorでwarnHandlingNanosを設定する方法の修正
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

\ `TraceLoggingInterceptorでwarnHandlingNanosを設定する <http://terasolunaorg.github.io/guideline/5.4.2.RELEASE/ja/ArchitectureInDetail/GeneralFuncDetail/Logging.html#tracelogginginterceptor>`_\ 実装例が修正されました。

以前の実装例では\ ``TraceLoggingInterceptor``\の\ ``warnHandlingNanos``\プロパティに数式\ ``#{10 * 1000 * 1000 * 1000}``\を指定し、Controllerの処理時間が10000000000ナノ秒（10秒）を超えるとWARNログが出力することを期待していました。
実際には10000000000はintの最大値2147483647を超えるためオーバーフローによって1410065412が指定され、Controllerの処理時間が1410065412ナノ秒（約1.4秒）を超えるとWARNログが出力されてしまう形となります。

**[手順が必要なケース]**

以下のケースと一致する場合は、次の修正を行ってください。

* \ ``TraceLoggingInterceptor``\の\ ``warnHandlingNanos``\プロパティに、int型の数式かint型の数式を値として持つプロパティを指定している場合。

**[修正方法]**

\ ``warnHandlingNanos``\の設定を以下のいずれかのように変更してください。

【修正前】

.. code-block:: xml

    <mvc:interceptors>
        <!-- omitted -->
        <mvc:interceptor>
            <mvc:mapping path="/**" />
            <mvc:exclude-mapping path="/resources/**" />
            <bean
                class="org.terasoluna.gfw.web.logging.TraceLoggingInterceptor">
                <property name="warnHandlingNanos" value="#{10 * 1000 * 1000 * 1000}" />
            </bean>
        </mvc:interceptor>
        <!-- omitted -->
    </mvc:interceptors>

【修正後】

* long型の数式を指定する

.. code-block:: xml

    <mvc:interceptors>
        <!-- omitted -->
        <mvc:interceptor>
            <mvc:mapping path="/**" />
            <mvc:exclude-mapping path="/resources/**" />
            <bean
                class="org.terasoluna.gfw.web.logging.TraceLoggingInterceptor">
                <property name="warnHandlingNanos" value="#{10L * 1000L * 1000L * 1000L}" />
            </bean>
        </mvc:interceptor>
        <!-- omitted -->
    </mvc:interceptors>

* 固定値で指定する

.. code-block:: xml

    <mvc:interceptors>
        <!-- omitted -->
        <mvc:interceptor>
            <mvc:mapping path="/**" />
            <mvc:exclude-mapping path="/resources/**" />
            <bean
                class="org.terasoluna.gfw.web.logging.TraceLoggingInterceptor">
                <property name="warnHandlingNanos" value="10000000000" />
            </bean>
        </mvc:interceptor>
        <!-- omitted -->
    </mvc:interceptors>


[Step 4] 共通ライブラリ使用時に不要な依存性が引き込まれてしまうバグ解消に伴う修正
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

5.4.1の共通ライブラリでは、バグにより不要な\ ``commons-logging``\への依存関係を持っていました。

このバグは、Spring IO PlatformからSpring FrameworkおよびSpring Securityを独自にバージョンアップしていたことが原因で発生していましたが、
5.4.2では、独自のバージョンアップを行わないため発生しなくなりました。

**[手順が必要なケース]**

この手順は任意ですが、以下のケースに一致する場合は、次の修正を適用することを推奨します。

* \ ``commons-logging``\の除外設定を行っている。

**[修正方法]**

以下の実装例を参考に、不要となった\ ``commons-logging``\の除外設定を削除してください。

* \ ``pom.xml``\の定義例

.. code-block:: xml

    <dependencyManagement>
      <dependencies>
        <!-- ### 削除箇所 開始 ### -->
        <dependency>
          <groupId>org.springframework</groupId>
          <artifactId>spring-core</artifactId>
          <exclusions>
            <exclusion>
              <groupId>commons-logging</groupId>
              <artifactId>commons-logging</artifactId>
            </exclusion>
          </exclusions>
        </dependency>
        <!-- ### 削除箇所 終了 ### -->

        <!-- omitted -->

      </dependencies>
    </dependencyManagement>

**[備考]**

\ ``commons-logging``\の除外設定を行っておらず、当該APIを誤って使用していた場合は、バージョンアップによりコンパイルエラーとなります。
この場合、\ ``commons-logging``\から\ ``SLF4J``\のAPIに置き換えることをご検討ください。


[Step 5] `terasoluna-gfw-common` に新規コードリスト `SimpleReloadableI18nCodeList` を追加
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

`terasoluna-gfw-common` に新規コードリスト `SimpleReloadableI18nCodeList` を追加いたしました。

`SimpleReloadableI18nCodeList` は国際化に対応した `SimpleI18nCodeList` をリロード可能としたものになります。
`JdbcCodeList` を内包する `SimpleI18nCodeList` を利用している場合は `SimpleReloadableI18nCodeList` に変更することで、
アプリケーションを再起動することなくコードリストのリロードが可能となります。

**[手順が必要なケース]**

この手順の適用は任意です。`JdbcCodeList` を内包する `SimpleI18nCodeList` を利用している場合は、必要に応じて次の修正を行ってください。

**[修正方法]**

Bean定義ファイルのクラス名 `SimpleI18nCodeList` を `SimpleReloadableI18nCodeList` に変更します。

【修正前】

.. code-block:: xml

    <bean id="CL_I18N_PRICE"
        class="org.terasoluna.gfw.common.codelist.i18n.SimpleI18nCodeList">
        <property name="rowsByCodeList">
            <util:map>
                <entry key="en" value-ref="(en用JdbcCodeListのID)" />
                <entry key="ja" value-ref="(ja用JdbcCodeListのID)" />
            </util:map>
        </property>
    </bean>

【修正後】

.. code-block:: xml

    <bean id="CL_I18N_PRICE"
        class="org.terasoluna.gfw.common.codelist.i18n.SimpleReloadableI18nCodeList">
        <property name="rowsByCodeList">
            <util:map>
                <entry key="en" value-ref="(en用JdbcCodeListのID)" />
                <entry key="ja" value-ref="(ja用JdbcCodeListのID)" />
            </util:map>
        </property>
    </bean>

コードリストの更新方法については、開発ガイドラインの\ `コードリストをリロードする場合 <http://terasolunaorg.github.io/guideline/5.4.2.RELEASE/ja/ArchitectureInDetail/WebApplicationDetail/Codelist.html#codelisttaskscheduler>`_\を参照してください。


[Step 6] `@ExistInCodeList` で `Number` 型をサポートするよう改善
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

入力された値がコードリストに定義されていることを検証する `@ExistInCodeList` で、`Number` 型（ `Integer` 型や `Long` 型など）のフィールドを検証できるよう改善されました。

従来の `@ExistInCodeList` では検証可能な型が `Character` 型および `CharSequence` 型のみであったため、
数値の入力を受け付けるFormオブジェクトのフィールドであっても `String` 型とせざるを得ない場合がありましたが、
今回の改善により適切な型のフィールドを定義することが可能となります。

**[手順が必要なケース]**

この手順の適用は任意です。以下のケースに当てはまる場合、必要に応じて修正を行ってください。

* 従来の `@ExistInCodeList` で検証するために、数値の入力を受け付けるFormオブジェクトのフィールドを `String` 型等にしている場合。

**[修正方法]**

Formオブジェクトの `String` 型フィールドを適切な型に変更し、必要に応じて `String` 型から適切な型への変換ロジックを削除します。

【修正前】

* Formオブジェクト

.. code-block:: java

    public class SampleForm {

        @ExistInCodeList(codeListId = "CL_MONTH")
        private String month;

        // ommited getter and setter
    }

* Controller

.. code-block:: java

    @RequestMapping
    public String handle(@Valid SampleForm form, BindingResult result) {

        Integer month = Integer.valueOf(form.getMonth());

        // ommited logics
    }

【修正後】

* Formオブジェクト

.. code-block:: java

    public class SampleForm {

        @ExistInCodeList(codeListId = "CL_MONTH")
        private Integer month;

        // ommited getter and setter
    }

* Controller

.. code-block:: java

    @RequestMapping
    public String handle(@Valid SampleForm form, BindingResult result) {

        Integer month = form.getMonth();

        // ommited logics
    }


[Step 7] 独自カスタマイズした `CodeList` の定義方法の修正
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

開発ガイドラインの\ `コードリストを独自カスタマイズする方法 <http://terasolunaorg.github.io/guideline/5.4.2.RELEASE/ja/ArchitectureInDetail/WebApplicationDetail/Codelist.html#originalcustomizecodelist>`_\ の実装例が修正されました。

以前の実装例では `@Component` を用いてコードリストをコンポーネント登録していましたが、コードリストのBean定義を `xxx-codelist.xml` に集約するため、定義方法が修正されました。

**[手順が必要なケース]**

この手順の適用は任意です。独自カスタマイズしたコードリストを実装している場合は、必要に応じて次の修正を行ってください。

**[修正方法]**

独自カスタマイズしたコードリストから `@Component` を削除し、`xxx-codelist.xml` でBean定義を行うように変更してください。
また、 `@Inject` を利用してインジェクションを行っている場合は、フィールドの `Setter` を定義し、Bean定義の `property` タグを利用するように変更してください。

【修正前】

* 独自カスタマイズしたコードリストの実装例

.. code-block:: java

    @Component("CL_YEAR")
    public class DepYearCodeList extends AbstractCodeList {

        @Inject
        JodaTimeDateFactory dateFactory;

        // omitted

    }


【修正後】

* 独自カスタマイズしたコードリストの実装例

.. code-block:: java

    public class DepYearCodeList extends AbstractCodeList {

        private JodaTimeDateFactory dateFactory;

        public void setDateFactory(JodaTimeDateFactory dateFactory) {
            this.dateFactory = dateFactory;
        }

        // omitted

    }


* `xxx-codelist.xml` の定義例

.. code-block:: java

    <bean id="CL_YEAR" class="com.example.sample.domain.codelist.DepYearCodeList">
        <property name="dateFactory" ref="dateFactory" />
    </bean>


[Step 8] `terasoluna-gfw-validator` に新規制約アノテーション `@ByteSize` を追加
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

`terasoluna-gfw-validator` に新規制約アノテーション `@ByteSize` を追加いたしました。

`@ByteMin` と `@ByteMax` を併用してバイト長の範囲チェックを行っている場合は、`@ByteSize` を利用することでパフォーマンスの向上が期待できます。

**[手順が必要なケース]**

この手順の適用は任意ですが、次のケースに当てはまる場合は、修正を行うことを推奨します。

* `@ByteMin` と `@ByteMax` を併用してバイト長の範囲チェックを行っている場合。

**[修正方法]**

`@ByteMin` と `@ByteMax` を `@ByteSize` に変更します。

【修正前】

.. code-block:: java

    public class SampleForm {

        @ByteMin(10)
        @ByteMax(20)
        private String target;

        // ommited getter and setter
    }

【修正後】

.. code-block:: java

    public class SampleForm {

        @ByteSize(min = 10, max = 20)
        private String target;

        // ommited getter and setter
    }

なお、この変更に併せて、`@ByteMin` と `@ByteMax` で `value` 属性（最小/最大バイト数）に不正な値を設定した場合には
実行時に `IllegalArgumentException` がスローされるよう変更されました。

この場合、元々作りこまれていたプログラムバグが顕在化した形になりますので、必ず設定値の見直しを行ってください。


[Step 9] HTMLファイルにインターセプターが適用されないことへの対応
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

ブランクプロジェクトの\ ``<mvc:interceptor>``\の定義から、\ ``.html``\で終わるパスを対象外とする設定が削除されました。

これはWebアプリ内の静的リソースであるHTMLファイルに対してインターセプターを適用しないための設定でしたが、静的リソースには機能していないことが判明したためです。

この変更により、リクエストパスに\ ``.html``\を付与した場合も正常にインターセプターが適用されるようになりました。

**[手順が必要なケース]**

この手順の適用は必須です。

**[修正方法]**

\ ``spring-mvc.xml``\に定義されている全ての\ ``<mvc:interceptor>``\から、\ ``<mvc:exclude-mapping path="/**/*.html" />``\を削除してください。

* \ ``spring-mvc.xml``\の定義例

        <!-- omitted -->

        <mvc:interceptor>
            <mvc:mapping path="/**" />
            <mvc:exclude-mapping path="/resources/**" />
            <mvc:exclude-mapping path="/**/*.html" /> <!-- ### 削除箇所 ### -->
            <!-- omitted -->
        </mvc:interceptor>

        <!-- omitted -->

    </mvc:interceptors>


[Step 10] JMSに関連するBean定義の記載ファイル変更に伴う修正
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

開発ガイドラインの\ `JMSの実装例 <http://terasolunaorg.github.io/guideline/5.5.1.RELEASE/ja/ArchitectureInDetail/MessagingDetail/JMS.html#how-to-use>`_\にて、Bean定義を記載するファイルの整理が行われました。

**[手順が必要なケース]**

この手順の適用は任意ですが、以下のケースに当てはまる場合は、次の修正を行うことを推奨します。

* JMSについて、開発ガイドラインに準拠した実装を行っている。

**[修正方法]**

各定義を記載するBean定義ファイルが以下のように変更されました。

.. tabularcolumns:: |p{0.30\linewidth}|p{0.30\linewidth}
.. list-table::
    :header-rows: 1
    :widths: 50 25 25

    * - 定義クラス
      - 変更前
      - 変更後
    * - javax.jms.ConnectionFactory
      - [projectName]-infra.xml
      - [projectName]-env.xml
    * - org.springframework.jms.support.destination.JndiDestinationResolver
      - [projectName]-infra.xml
      - [projectName]-env.xml
    * - org.springframework.jms.connection.CachingConnectionFactory
      - [projectName]-infra.xml
      - [projectName]-env.xml
    * - org.springframework.jms.connection.JmsTransactionManager
      - [projectName]-domain.xml
      - [projectName]-infra.xml
    * - org.springframework.data.transaction.ChainedTransactionManager
      - [projectName]-env.xml
      - [projectName]-infra.xml


また、 `ConnectionFactory` をアプリケーションサーバで定義を行う場合についても、定義箇所は上記表のとおり `[projectName]-infra.xml` から `[projectName]-env.xml` に変更が行われました。

**[備考]**

開発環境と本番環境で異なるMQ製品を使用し、Bean定義の設定が環境ごとに異なる場合は、開発ガイドライン通りに定義を行えない場合があります。
\ ``jms:listener-container``\等の一部のBean定義は、プロパティプレースホルダで設定を置き換えすることができないため、 `[projectName]-env.xml` に定義を行いMavenのプロファイルを用いて設定を切り替える必要があります。


[Step 11] JDBCドライバーのバージョンの変更
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

ブランクプロジェクトのpomファイルで、 `PostgreSQL JDBC Driver` のバージョン定義を更新しました。

PostgreSQLのJDBCドライバーは上位互換性が保障されているため、最新バージョンを使用することを推奨します。

**[手順が必要なケース]**

この手順の適用は任意ですが、次のケースに当てはまる場合は、修正を行うことを推奨します。

* PostgreSQL 8.2以降のバージョンを使用している。

**[修正方法]**

pomファイルのプロパティを修正してください。

* pom.xml

.. code-block:: xml

    <properties>
        <!-- omitted -->
        <postgresql.version>42.2.5.jre7</postgresql.version> <!-- ### 修正箇所 ### -->
        <!-- omitted -->
    </properties>


\ ``postgresql.version``\プロパティに指定する値は、動作環境のJavaバージョンにより異なります。

* Java SE 8：\ ``42.2.5``\
* Java SE 7：\ ``42.2.5.jre7``\


[Step 12] Maven CentralのSNAPSHOTリポジトリの定義の削除
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

ブランクプロジェクトのpomファイルから、参照するリポジトリとしてSonatype Nexus Snapshotsの定義を削除しました。

これにより、SNAPSHOTバージョンのライブラリを参照することができなくなります。

SNAPSHOTバージョンは開発中のライブラリであり、プロジェクト内において開発中のものを除き、使用することは推奨いたしません。

**[手順が必要なケース]**

この手順の適用は任意です。必要に応じて、次の修正を行ってください。

**[修正方法]**

プロジェクトの\ ``pom.xml``\より、以下の定義を削除してください。

.. code-block:: xml

    <!-- omitted -->

    </organization>
    <!-- ### 削除開始 ### -->
    <repositories>
        <repository>
            <id>sonatype-nexus-snapshots</id>
            <name>Sonatype Nexus Snapshots</name>
            <url>https://oss.sonatype.org/content/repositories/snapshots</url>
            <releases>
                <enabled>false</enabled>
            </releases>
            <snapshots>
                <enabled>true</enabled>
            </snapshots>
        </repository>
    </repositories>
    <!-- ### 削除終了 ### -->
    <build>

    <!-- omitted -->


[Step 13] pom.xmlに設定しているiTextの定義例に不要な除外設定が存在したことへの対応
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

5.4.1の開発ガイドラインの `カスタムViewの実装 <http://terasolunaorg.github.io/guideline/5.4.1.RELEASE/ja/ArchitectureInDetail/WebApplicationDetail/FileDownload.html#view>`_ には、
iTextを利用するために、\ ``pom.xml``\に定義していた依存関係の設定例に、iTextが依存するいくつかのライブラリを除外する設定がありました。

この設定は、TERASOLUNA Global Frameworkが利用するitext 4.2.1では正しい設定でしたが、
TERASOLUNA Server Framework for Java 5.4.xまでで利用するitext 2.1.7では誤った設定であったため、5.4.2で修正されました。

5.4.1までの誤った設定では、不要なライブラリ\ ``org.bouncycastle:bcprov-jdk14:1.38``\がアプリケーションに含まれていました。

**[手順が必要なケース]**

iTextを利用し、開発ガイドラインの記載例の通りに\ ``pom.xml``\に依存関係の設定を行っている場合

**[修正方法]**

\ ``pom.xml``\を以下のように修正してください。

【修正前】

.. code-block:: xml

    <dependencies>
        <!-- omitted -->
        <dependency>
            <groupId>com.lowagie</groupId>
            <artifactId>itext</artifactId>
            <exclusions>
                <exclusion>
                    <artifactId>xml-apis</artifactId>
                    <groupId>xml-apis</groupId>
                </exclusion>
                <exclusion>
                    <artifactId>bctsp-jdk14</artifactId>
                    <groupId>org.bouncycastle</groupId>
                </exclusion>
                <exclusion>
                    <artifactId>jfreechart</artifactId>
                    <groupId>jfree</groupId>
                </exclusion>
                <exclusion>
                    <artifactId>dom4j</artifactId>
                    <groupId>dom4j</groupId>
                </exclusion>
                <exclusion>
                    <groupId>org.swinglabs</groupId>
                    <artifactId>pdf-renderer</artifactId>
                </exclusion>
                <exclusion>
                      <groupId>org.bouncycastle</groupId>
                      <artifactId>bcprov-jdk14</artifactId>
                  </exclusion>
              </exclusions>
          </dependency>
          <dependency>
              <groupId>org.bouncycastle</groupId>
              <artifactId>bcprov-jdk14</artifactId>
              <version>1.38</version>
          </dependency>
    </dependencies>

【修正後】

.. code-block:: xml

    <dependencies>
        <!-- omitted -->
        <dependency>
            <groupId>com.lowagie</groupId>
            <artifactId>itext</artifactId>
        </dependency>
    </dependencies>


[Step 14] ページネーションの検索結果をSQLでソートする方法の追加に伴う修正
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

開発ガイドラインのMybatis3を使用したEntityの検索処理に、ページネーション検索の結果をソートする
\ `実装例 <http://terasolunaorg.github.io/guideline/5.4.2.RELEASE/ja/ArchitectureInDetail/DataAccessDetail/DataAccessMyBatis3.html#dataaccessmybatis3howtousefindpageusingsort>`_\が追加されました。

この実装例では `Pageable` オブジェクトの `sort` プロパティを利用して、SQLで検索結果のソートを行います。

**[手順が必要なケース]**

この手順の適用は任意ですが、以下のケースに当てはまる場合は、次の修正を行うことを推奨します。

* Mybatis3を使用したページネーション検索で、SQLでのソートを独自に実装している。

**[修正方法]**

開発ガイドラインの\ `実装例 <http://terasolunaorg.github.io/guideline/5.4.2.RELEASE/ja/ArchitectureInDetail/DataAccessDetail/DataAccessMyBatis3.html#dataaccessmybatis3howtousefindpageusingsort>`_\を確認し、実装を修正してください。

MyBatis3で `Pageable` オブジェクトを利用した検索結果のソートを行う場合、ソート条件は置換変数を使用して埋め込む必要があるため、SQL Injectionが発生する可能性があります。
独自の実装を行っている場合は特に、SQL Injectionを考慮し適切に対策が行われているかの確認を行ってください。

詳細は\ `SQL Injection対策 <http://terasolunaorg.github.io/guideline/5.4.2.RELEASE/ja/ArchitectureInDetail/DataAccessDetail/DataAccessMyBatis3.html#dataaccessmybatis3howtousesqlinjectioncountermeasure>`_\を参照してください。


[Step 15] リダイレクトURIのホワイトリストチェックの仕様が変更されたことへの対応
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Spring Security OAuth 2.0.17 より、リダイレクトURIのホワイトリストチェックの仕様が変更されました。

クライアントが認可リクエスト時に申告するリダイレクトURIについて、2.0.16以前では認可サーバに登録されたリダイレクトURIのパス配下であることを確認していましたが、2.0.17ではパスと完全一致することを確認するようになりました。
そのため、認可サーバにはリダイレクトするすべてのパスを登録する必要があります。

**[手順が必要なケース]**

リダイレクトURIのホワイトリストに登録されているパスがリダイレクトするパスと完全一致していない場合。

**[修正方法]**

リダイレクトURIのホワイトリストに、リダイレクトするすべてのパスを登録するように修正してください。

開発ガイドラインの `クライアントの認証 <http://terasolunaorg.github.io/guideline/5.4.1.RELEASE/ja/Security/OAuth.html#oauthauthorizationserverclientauthentication>`_ に準拠した実装の場合は、認証パラメータを管理するDBのテーブルにリダイレクトURIのレコードを追加してください。


[Step 16] セキュリティヘッダが書き込まれるタイミングが変更されたことに伴う対応
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Spring Securityのセキュリティヘッダを書き込む\ ``HeaderWriterFilter``\において、
Spring Security 4.2.4では、フィルタ実行時（リクエスト受付時）にセキュリティヘッダの書き込みを行っていましたが、
Spring Security 4.2.5以降ではレスポンスのコミット時にセキュリティヘッダの書き込みを行うよう変更されました。
これにより、Controller等の処理より後にセキュリティヘッダが書き込まれるようになりました。

この変更により、「Spring Securityによって必ずCache-Controlヘッダが書き込まれることにより、Controller等で書き込んだ同ヘッダが有効にならない事象」が解決されました。

ただし、この変更は不完全であり、Cache-Controlヘッダとそれ以外のセキュリティヘッダにより動作が異なります。

* Cache-Controlヘッダ

  | レスポンスのコミット時にCache-Controlヘッダがない場合、Spring SecurityによってCache-Controlヘッダが書き込まれます。
  | Controller等で同ヘッダが書き込まれた場合は、Spring Securityによる書き込みは行われません。

* Cache-Controlヘッダ以外

  | レスポンスのコミット時にSpring Securityによって必ず該当のセキュリティヘッダが書き込まれます。
  | Controller等で同ヘッダが書き込まれた場合は、従来と同様に重複するがその順序が異なります。
 
詳細は、開発ガイドラインの \ `セキュリティヘッダの選択 <http://terasolunaorg.github.io/guideline/5.4.2.RELEASE/ja/Security/LinkageWithBrowser.html#id7>`_\ の
Warning「個別に付与したセキュリティヘッダがSpring Securityにより上書き（追加）される問題」をご参照ください。

また、**この変更はDelegatingRequestMatcherHeaderWriterの動作に大きく影響します。**

具体的には、\ ``DelegatingRequestMatcherHeaderWriter``\が委譲する\ ``RequestMatcher``\によるリクエストパスの判定は、セキュリティヘッダの書き込み時に行われます。
このタイミングが変更されたことにより、リクエストがフォワードやインクルードされた場合、リクエストパスが変更され意図した通りにリクエストパスの判定が行われなくなりました。

以下に、それぞれの詳細と修正方法を解説します。

Cache-Controlヘッダの書き込みタイミング変更
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

以下の２点の影響があります。

* ユースケースごとに異なるキャッシュ制御が可能になった

  | Controller等でCache-Controlヘッダが書き込まれた場合は、Spring Securityによる書き込みが行われなくなりました。
  | これにより、ユースケースごとに異なるキャッシュ制御が可能になりました。

* \ ``SystemExceptionResolver``\の\ ``preventResponseCaching``\プロパティと併用した場合の挙動が変更された

  | \ ``SystemExceptionResolver``\の\ ``preventResponseCaching``\プロパティとSpring SecurityのCache-Controlヘッダを併用した場合、\ ``SystemExceptionResolver``\が有効になるようになりました。
  | これにより、例外時のみ異なるキャッシュ制御が行われるようになります。

このうち、後者の\ ``SystemExceptionResolver``\については移行上の問題となるケースがあるので、対策することを推奨します。

**[手順が必要なケース]**

以下の全てに当てはまる場合は対応が必要です。

* Spring SecurityのCache-Controlヘッダを有効にしている
* \ ``SystemExceptionResolver``\の\ ``preventResponseCaching``\プロパティを有効（\ ``true``\）にしている

**[修正方法]**

* \ ``SystemExceptionResolver``\の\ ``preventResponseCaching``\プロパティを無効（\ ``false``\）にします。
  開発ガイドラインの \ `HTTPレスポンスのキャッシュ制御有無 <http://terasolunaorg.github.io/guideline/5.4.2.RELEASE/ja/ArchitectureInDetail/WebApplicationDetail/ExceptionHandling.html#http>`_\ をご参照ください。

Cache-Controlヘッダ以外の書き込みタイミング変更
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

Spring Securityが書き込むセキュリティヘッダと同ヘッダがControllerやViewで書き込まれた場合は、従来と同様に重複しますがその順序が異なります。
これにより、ブラウザで異なる解釈をされ挙動が変更される可能性があります。

また、このレスポンスを受け取るクライアントアプリケーションやテストコードでも、順序の変更に対応する必要がある場合があります。

**[手順が必要なケース]**

以下の全てに当てはまる場合は対応が必要です。

* Spring Securityのセキュリティヘッダを有効にしている
* 同ヘッダをControllerやViewで書き込んでいる

**[修正方法]**

クライアントアプリケーションやテストコードのうち、セキュリティヘッダを参照している箇所を見直します。

**[備考]**

通常、同一のヘッダを重複登録しないよう設計すべきですが、
重複登録されるヘッダの順序変更による影響を許容できない場合は、後述の「Spring Security 4.2.4の実装に戻す方法」による対応もご検討ください。

DelegatingRequestMatcherHeaderWriterで意図した通りにリクエストパスの判定が行われない問題
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

具体的には、\ ``DelegatingRequestMatcherHeaderWriter``\が委譲する\ ``RequestMatcher``\によるリクエストパスの判定は、セキュリティヘッダの書き込み時に行われます。
このタイミングが変更されたことにより、リクエストがフォワードやインクルードされた場合、リクエストパスが変更され意図した通りにリクエストパスの判定が行われなくなりました。

特にTilesを使用するアプリケーションでは、Tilesによりリクエストがフォワードされるため、\ ``DelegatingRequestMatcherHeaderWriter``\が正常に動作しなくなる場合があります。  
詳細は、開発ガイドラインの \ `リクエストパターン毎のセキュリティヘッダの出力 <http://terasolunaorg.github.io/guideline/5.4.2.RELEASE/ja/Security/LinkageWithBrowser.html#id12>`_\ の
Warning「指定したパスが意図した通りに認識されない問題」をご参照ください。

**[手順が必要なケース]**

\ ``DelegatingRequestMatcherHeaderWriter``\を利用してリクエストのパターン毎にセキュリティヘッダの出力を制御しており、以下のいずれかに当てはまる場合は対応が必要です。

* Controllerでリクエストのフォワード（返却値にforward:を付与）を行っている
* JSPでリクエストのフォワード（jsp:forwardタグ等を利用）やインクルード（jsp:includeタグ等を利用）を行っている
* Tilesを使用し、Tilesによりリクエストがフォワードされている
* 上記以外に任意のフォワードやインクルードを行っている

上記のうち、Tilesは扱うJSPの容量により、フォワードされる場合とされない場合があることを確認しています。

**[修正方法]**

以下のいずれかの修正を行います。

* \ ``HeaderWriterFilter``\と\ ``DelegatingRequestMatcherHeaderWriter``\を独自に実装し、フィルタ実行時にリクエストパスを判定する。
* \ ``DelegatingRequestMatcherHeaderWriter``\が委譲する\ ``RequestMatcher``\を拡張し、フォワードやインクルード元のリクエストパスを判定する。

詳細は、 \ `spring-security#6338 <https://github.com/spring-projects/spring-security/issues/6338>`_\ を参照ください。

なお、上記の方法はTERASOLUNA Server Framework for Javaとして動作を保証するものではありません。
開発プロジェクトにおいて十分な動作検証を行ってください。

Spring Security 4.2.4の実装に戻す方法
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

推奨いたしませんが、上記の変更および対策が許容されない場合、
移行前のバージョンに準拠した\ ``HeaderWriterFilter``\を独自に実装することで、移行前のバージョンの動作を再現することが可能です。

実装方法は、 \ `5.3.2の開発ガイドラインのセキュリティヘッダの選択 <http://terasolunaorg.github.io/guideline/5.3.2.RELEASE/ja/Security/LinkageWithBrowser.html#id5>`_\ の
Warning「アプリケーションサーバによってはCache-Controlヘッダが正しく設定されない問題」をご参照ください。

Spring Security 4.2.4の\ ``HeaderWriterFilter``\については、 \ `HeaderWriterFilter.java <https://github.com/spring-projects/spring-security/blob/4.2.4.RELEASE/web/src/main/java/org/springframework/security/web/header/HeaderWriterFilter.java>`_\ を参照ください。

期待する動作となるかどうか、開発プロジェクトにおいて十分な動作検証を行ってください。


[Step 17] ランダムなソルトを使用する `MessageDigestPasswordEncoder` が追加されたことに伴う修正
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Spring Security 4.2.6 からランダムなソルトを使用する\ ``org.springframework.security.crypto.password.MessageDigestPasswordEncoder``\が追加され、従来提供されていた\ ``org.springframework.security.authentication.encoding.MessageDigestPasswordEncoder``\は非推奨となりました。

これに伴い、5.4.2版開発ガイドラインでは「非推奨パッケージのPasswordEncoderの利用」を「\ `非推奨アルゴリズムのPasswordEncoderの利用 <http://terasolunaorg.github.io/guideline/5.4.2.RELEASE/ja/Security/Authentication.html#passwordencoder>`_\」と改め、\ ``ShaPasswordEncoder``\の代わりに\ ``org.springframework.security.crypto.password.MessageDigestPasswordEncoder``\を使用するよう変更しました。

固定のソルトを使用し続けることはセキュリティ上のリスクが伴うことから、\ ``org.springframework.security.crypto.password.PasswordEncoder``\実装クラスに移行することを推奨します。
使用するハッシュ化アルゴリズムに制約が存在しない場合は開発ガイドラインで紹介する\ `BCryptPasswordEncoder <http://terasolunaorg.github.io/guideline/5.4.2.RELEASE/ja/Security/Authentication.html#bcryptpasswordencoder>`_\に移行することを推奨します。
ハッシュ化アルゴリズムの制約が存在し、\ ``SHA-1``\や\ ``SHA-256``\、\ ``MD5``\等を使用しなくてはいけない場合は\ ``MessageDigestPasswordEncoder``\を使用してください。

**[手順が必要なケース]**

非推奨アルゴリズムの\ ``org.springframework.security.authentication.encoding.PasswordEncoder``\（\ ``ShaPasswordEncoder``\等）を利用している場合。

**[修正方法]**

従来の非推奨アルゴリズムの\ ``PasswordEncoder``\の代わりに、\ ``MessageDigestPasswordEncoder``\（\ ``org.springframework.security.crypto.password.PasswordEncoder``\の実装クラス）を使用します。

\ ``org.springframework.security.crypto.password.PasswordEncoder``\の実装クラスはソルトがランダムに決まる仕様であるため、ソルトを指定することはできません。
生成されたソルトは以下のフォーマットでハッシュ値の前に付与されます。

    {\ ``salt``\}\ ``hashValue``

5.4.1版開発ガイドラインの\ `ShaPasswordEncoderの利用 <http://terasolunaorg.github.io/guideline/5.4.1.RELEASE/ja/Security/Authentication.html#shapasswordencoder>`_\の実装から移行する場合は、以下のように書き換えます。

\ ``MessageDigestPasswordEncoder``\を\ ``applicationContext.xml``\にBean定義してください。

【修正前】

.. code-block:: xml

    <bean id ="passwordEncoder"
        class="org.springframework.security.authentication.encoding.ShaPasswordEncoder">
        <constructor-arg value="512" />
        <property name="iterations" value="1000" />
    </bean>


【修正後】

.. code-block:: xml

    <bean id="passwordEncoder"
        class="org.springframework.security.crypto.password.MessageDigestPasswordEncoder">
        <constructor-arg name="algorithm" value="SHA-512" />
        <property name="iterations" value="1000" />
    <bean>


spring-security.xmlの定義を以下のように修正します。

【修正前】

.. code-block:: xml

    <bean id="authenticationProvider"
        class="org.springframework.security.authentication.dao.DaoAuthenticationProvider">
        <!-- omitted -->
        <property name="saltSource" ref="saltSource" />
        <property name="userDetailsService" ref="userDetailsService" />
        <property name="passwordEncoder" ref="passwordEncoder" />
    </bean>

    <bean id="saltSource"
        class="org.springframework.security.authentication.dao.ReflectionSaltSource">
        <property name="userPropertyToUse" value="username" />
    </bean>


【修正後】

.. code-block:: xml

    <bean id="authenticationProvider"
        class="org.springframework.security.authentication.dao.DaoAuthenticationProvider">
        <!-- omitted -->
        <property name="userDetailsService" ref="userDetailsService" />
        <property name="passwordEncoder" ref="passwordEncoder" />
    </bean>


既に固定のソルトでハッシュ化されたパスワードに対応するため、\ ``UserDetails``\に以下の処理を追加します。

パスワードにソルトが付与されていない（文字列の先頭が\ ``{``\でない）場合は、ソルトをパスワードの先頭に付与します。

* UserDetailsの実装クラスへの処理の追加例

.. code-block:: java

    public class AccountUserDetails implements UserDetails {

        private final Account account;
        private final Collection<GrantedAuthority> authorities;

        public AccountUserDetails(Account account,
                Collection<GrantedAuthority> authorities) {
            this.account = account;
            this.authorities = authorities;
        }

        public String getPassword() {
            // 追加箇所 開始
            if(!account.getPassword().startsWith("{")){
                return "{" + getUsername() + "}" + account.getPassword();
            }
            // 追加箇所 終了
            return account.getPassword();
        }

        public String getUsername() {
            return account.getUsername();
        }

        // ommited

    }


\ ``MessageDigestPasswordEncoder``\はハッシュ化したパスワードにソルトを付与するため、ハッシュ値が移行前より長くなります。
データベースでは適宜カラムサイズを変更する必要があります。

詳細については、開発ガイドラインの\ `MessageDigestPasswordEncoderの利用 <http://terasolunaorg.github.io/guideline/5.4.2.RELEASE/ja/Security/Authentication.html#messagedigestpasswordencoder>`_\を参照してください。


[Step 18] Lazy Loadを行う関連Entityの引き継ぎの注意点追加に伴う対応
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

開発ガイドラインの `OpenEntityManagerInViewInterceptorの設定 <http://terasolunaorg.github.io/guideline/5.4.2.RELEASE/ja/ArchitectureInDetail/DataAccessDetail/DataAccessJpa.html#openentitymanagerinviewinterceptor>`_ にて
新たにWarning「意図せぬLazyInitializationExceptionの発生を防止するために」が追加されました。

Lazy Loadを行う関連Entity（Entityの関連付けアノテーションのfetch属性に指定された値が \ ``javax.persistence.FetchType#LAZY``\ のもの）について、
EntityをEntityManagerの生存期間外まで引き継いでしまうと、意図せぬところで \ ``org.hibernate.LazyInitializationException``\ が発生する恐れがあります。

特に、セッションやフラッシュスコープ等、リクエストを跨いで保存する場合に注意する必要があります。

**[手順が必要なケース]**

この手順の適用は任意ですが、以下の全てに当てはまる場合は、次の修正を行うことを推奨します。

* 関連EntityのLazy Loadを行なっている。
* 当該Entityをセッションやフラッシュスコープに格納している。

**[修正方法]**

| セッションやフラッシュスコープに格納する際、関連EntityをディープコピーしてLazy Loadを発生させてください。
| 以下の例ではDozerを利用してディープコピーしていますが、必ずしもDozerを利用する必要はありません。

【修正前】

.. code-block:: java

    public String handle(RedirectAttributes attributes) {

        Entity entity = service.findEntity();

        // 主Entityから取り出した関連Entityをそのままフラッシュスコープに格納している
        attributes.addFlashAttribute("relatedEntity", entity.getRelatedEntity());
    }

【修正後】

.. code-block:: java

    @Inject
    Mapper beanMapper;

    public String handle(RedirectAttributes attributes) {

        Entity entity = service.findEntity();

        // 主Entityから取り出した関連EntityをDozerでディープコピーしてフラッシュスコープに格納している
        ReleatedEntity relatedEntity = beanMapper.map(entity.getRelatedEntity(), RelatedEntity.class);
        attributes.addFlashAttribute("relatedEntity", relatedEntity);
    }


[Step 19] Collection<T>を使用したBean間のマッピングに関する記載の削除に伴う対応
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

5.4.1以前の開発ガイドラインでは `Collectionマッピング <http://terasolunaorg.github.io/guideline/5.4.1.RELEASE/ja/ArchitectureInDetail/GeneralFuncDetail/Dozer.html#collection>`_ のTodoにおいて、
\ ``Collection<T>``\を使用したマッピングは失敗する旨が記載されていました。

実際には、Dozer 5.5.1で\ ``Collection<T>``\を使用したマッピングに対応されたため、TERASOLUNA Server Framework for Javaの5.0.0以降を利用している場合、マッピングが可能です。

**[手順が必要なケース]**

この手順の適用は任意ですが、以下のケースに当てはまる場合は、次の修正を行うことを推奨します。

* \ ``Collection<T>``\をDozerを利用せず手動でコピーしている場合

**[修正方法]**

Dozerを利用してマッピングを行うように修正します。

修正後は、Dozer標準のマッピングで\ ``Collection<T>``\のマッピングができることを、テスト等実施してご確認ください。


[Step 20] @Dataと@NoArgsConstructorの付与順序によってコンパイルエラーが発生する事象への対応
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Lombok 1.16.22では、\ ``@Data``\と\ ``@NoArgsConstructor``\の付与順序によってはコンパイルエラーが発生する事象が確認されています。
具体的には、\ ``@Data``\により生成されたデフォルトコンストラクタを\ ``@NoArgsConstructor``\が再度生成することによりコンパイルエラーになる事象で、Lombok 1.18.0で修正されています。

この事象は、\ ``@NoArgsConstructor``\を\ ``@Data``\より上に付与することで回避が可能です。

詳細は、 `Lombok-1.16.22-constructor already defined in class <https://github.com/rzwitserloot/lombok/issues/1703>`_ を参照してください。

**[手順が必要なケース]**

\ ``@Data``\を\ ``@NoArgsConstructor``\より上に付与している場合

**[修正方法]**

\ ``@NoArgsConstructor``\を\ ``@Data``\より上に付与します。

【修正前】

.. code-block:: java

    @Data
    @NoArgsConstructor
    public class User {
        // ommited
    }

【修正後】

.. code-block:: java

    @NoArgsConstructor
    @Data
    public class User {
        // ommited
    }


5.4.2用のAppendix
--------------------------------------------------------------------------------

.. _Eclipse_WTP_Project:

Eclipse WTP Project使用時のライブラリ更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

この更新手順は、`release site <https://github.com/terasolunaorg/terasoluna-gfw-web-blank/releases/>`_
からダウンロードしたEclipse WTPプロジェクト向けです。

 .. note:: **凡例**

    | **[テーブルヘッダ]**

    | **Non** : O/R Mapperに非依存のブランクプロジェクト
    | **MB3** : MyBatis3用のブランクプロジェクト
    | **JPA** : JPA用のブランクプロジェクト

    | **[備考欄]**

    | \* : オペレーション対象

[Step 1]
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""
`Eclipse WTP Project of 5.4.2.RELEASE <https://github.com/terasolunaorg/terasoluna-gfw-web-blank/releases/tag/5.4.2.RELEASE>`_ をダウンロードしてください。

[Step 2]
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""
Eclipseが起動している場合、Eclipseを終了します。

[Step 3]
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""
``$YOUR_ECLIPSE_WTP_PROJECT/src/main/webapp/WEB-INF/lib`` のjarファイルを更新(削除して追加)してください。

.. tabularcolumns:: |p{0.25\linewidth}|p{0.30\linewidth}|p{0.30\linewidth}|p{0.05\linewidth}|p{0.05\linewidth}|p{0.05\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 25 30 30 5 5 5

    * - ライブラリ名
      - 削除ファイル
      - 追加ファイル
      - Non
      - MB3
      - JPA
    * - TERASOLUNA Server Framework for Java (5.x) Common Library
      - terasoluna-gfw-common-5.4.1.RELEASE.jar
      - terasoluna-gfw-common-5.4.2.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - terasoluna-gfw-jodatime-5.4.1.RELEASE.jar
      - terasoluna-gfw-jodatime-5.4.2.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - terasoluna-gfw-security-web-5.3.1.RELEASE.jar
      - terasoluna-gfw-security-web-5.4.2.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - terasoluna-gfw-web-5.4.1.RELEASE.jar
      - terasoluna-gfw-web-5.4.2.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - terasoluna-gfw-web-jsp-5.4.1.RELEASE.jar
      - terasoluna-gfw-web-jsp-5.4.2.RELEASE.jar
      - \*
      - \*
      - \*
    * - Spring Framework
      - spring-aop-4.3.14.RELEASE.jar
      - spring-aop-4.3.23.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-aspects-4.3.14.RELEASE.jar
      - spring-aspects-4.3.23.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-beans-4.3.14.RELEASE.jar
      - spring-beans-4.3.23.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-context-4.3.14.RELEASE.jar
      - spring-context-4.3.23.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-context-support-4.3.14.RELEASE.jar
      - spring-context-support-4.3.23.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-core-4.3.14.RELEASE.jar
      - spring-core-4.3.23.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-expression-4.3.14.RELEASE.jar
      - spring-expression-4.3.23.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-jdbc-4.3.14.RELEASE.jar
      - spring-jdbc-4.3.23.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-orm-4.3.14.RELEASE.jar
      - spring-orm-4.3.23.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-tx-4.3.14.RELEASE.jar
      - spring-tx-4.3.23.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-web-4.3.14.RELEASE.jar
      - spring-web-4.3.23.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-webmvc-4.3.14.RELEASE.jar
      - spring-webmvc-4.3.23.RELEASE.jar
      - \*
      - \*
      - \*
    * - Spring Data Commons
      - spring-data-commons-1.13.7.RELEASE.jar
      - spring-data-commons-1.13.20.RELEASE.jar
      - \*
      - \*
      - \*
    * - Spring Security
      - spring-security-acl-4.2.4.RELEASE.jar
      - spring-security-acl-4.2.12.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-security-config-4.2.4.RELEASE.jar
      - spring-security-config-4.2.12.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-security-core-4.2.4.RELEASE.jar
      - spring-security-core-4.2.12.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-security-taglibs-4.2.4.RELEASE.jar
      - spring-security-taglibs-4.2.12.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-security-web-4.2.4.RELEASE.jar
      - spring-security-web-4.2.12.RELEASE.jar
      - \*
      - \*
      - \*
    * - MyBatis3
      - mybatis-3.4.5.jar
      - mybatis-3.4.6.jar
      - \
      - \*
      - \
    * - MyBatis Spring
      - mybatis-spring-1.3.1
      - mybatis-spring-1.3.2
      - \
      - \*
      - \
    * - Spring Data JPA
      - spring-data-jpa-1.11.7.RELEASE.jar
      - spring-data-jpa-1.11.20.RELEASE.jar
      - \
      - \
      - \*
    * - Tiles
      - tiles-api-3.0.7.jar
      - tiles-api-3.0.8.jar
      - \*
      - \*
      - \*
    * - 
      - tiles-core-3.0.7.jar
      - tiles-core-3.0.8.jar
      - \*
      - \*
      - \*
    * - 
      - tiles-jsp-3.0.7.jar
      - tiles-jsp-3.0.8.jar
      - \*
      - \*
      - \*
    * - 
      - tiles-servlet-3.0.7.jar
      - tiles-servlet-3.0.8.jar
      - \*
      - \*
      - \*
    * - 
      - tiles-template-3.0.7.jar
      - tiles-template-3.0.8.jar
      - \*
      - \*
      - \*
    * - 
      - tiles-request-api-1.0.6.jar
      - tiles-request-api-1.0.7.jar
      - \*
      - \*
      - \*
    * - 
      - tiles-request-jsp-1.0.6.jar
      - tiles-request-jsp-1.0.7.jar
      - \*
      - \*
      - \*
    * - 
      - tiles-request-servlet-1.0.6.jar
      - tiles-request-servlet-1.0.7.jar
      - \*
      - \*
      - \*
    * - AspectJ
      - aspectjrt-1.8.10.jar
      - aspectjrt-1.8.14.jar
      - \*
      - \*
      - \*
    * - 
      - aspectjweaver-1.8.10.jar
      - aspectjweaver-1.8.14.jar
      - \*
      - \*
      - \*
    * - SLF4J
      - jcl-over-slf4j-1.7.25.jar
      - jcl-over-slf4j-1.7.26.jar
      - \*
      - \*
      - \*
    * - 
      - slf4j-api-1.7.25.jar
      - slf4j-api-1.7.26.jar
      - \*
      - \*
      - \*
    * - 
      - jackson-core-2.8.10.jar
      - jackson-core-2.8.11.jar
      - \*
      - \*
      - \*
    * - 
      - jackson-databind-2.8.10.jar
      - jackson-databind-2.8.11.3.jar
      - \*
      - \*
      - \*
    * - 
      - jackson-datatype-joda-2.8.10.jar
      - jackson-datatype-joda-2.8.11.jar
      - \*
      - \*
      - \*
    * - 
      - jackson-datatype-jsr310-2.8.10.jar
      - jackson-datatype-jsr310-2.8.11.jar
      - \*
      - \*
      - \*
    * - Hibernate Validator
      - hibernate-validator-5.3.5.Final.jar
      - hibernate-validator-5.3.6.Final.jar
      - \*
      - \*
      - \*
    * - Jboss Logging
      - jboss-logging-3.3.1.Final.jar
      - jboss-logging-3.3.2.Final.jar
      - \*
      - \*
      - \*
    * - Apache Commons Logging
      - commons-logging-1.2.jar
      - -
      - \*
      - \*
      - \*
    * - Apache Commons Pool2
      - commons-pool2-2.4.2.jar
      - commons-pool2-2.4.3.jar
      - \*
      - \*
      - \*
    * - Tomcat
      - tomcat-el-api-8.5.20.jar
      - tomcat-el-api-8.5.40.jar
      - \*
      - \*
      - \*
    * - 
      - tomcat-jsp-api-8.5.20.jar
      - tomcat-jsp-api-8.5.40.jar
      - \*
      - \*
      - \*
    * - 
      - tomcat-servlet-api-8.5.20.jar
      - tomcat-servlet-api-8.5.40.jar
      - \*
      - \*
      - \*


[Step 4]
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""
``$YOUR_ECLIPSE_WTP_PROJECT/testlib`` のjarファイルを更新(削除して追加)してください。

.. tabularcolumns:: |p{0.25\linewidth}|p{0.30\linewidth}|p{0.30\linewidth}|p{0.05\linewidth}|p{0.05\linewidth}|p{0.05\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 25 30 30 5 5 5

    * - ライブラリ名
      - 削除ファイル
      - 追加ファイル
      - Non
      - MB3
      - JPA
    * - Spring TestContext Framework
      - spring-test-4.3.14.RELEASE.jar
      - spring-test-4.3.23.RELEASE.jar
      - \*
      - \*
      - \*
    * - Tomcat Embed El
      - tomcat-embed-el-8.5.20.jar
      - tomcat-embed-el-8.5.40.jar
      - \*
      - \*
      - \*
    * - Gson
      - gson-2.8.1.jar
      - gson-2.8.5.jar
      - \*
      - \*
      - \*
    * - Apache HTTPClient
      - httpclient-4.5.3.jar
      - httpclient-4.5.8.jar
      - \*
      - \*
      - \*
    * - 
      - httpcore-4.4.6.jar
      - httpcore-4.4.11.jar
      - \*
      - \*
      - \*
    * - 
      - httpmime-4.5.3.jar
      - httpmime-4.5.8.jar
      - \*
      - \*
      - \*
    * - Jetty
      - jetty-io-9.4.6.v20170531.jar
      - jetty-io-9.4.15.v20190215.jar
      - \*
      - \*
      - \*
    * - 
      - jetty-util-9.4.6.v20170531.jar
      - jetty-util-9.4.15.v20190215.jar
      - \*
      - \*
      - \*
    * - 
      - jetty-http-9.4.6.v20170531.jar
      - jetty-http-9.4.15.v20190215.jar
      - \*
      - \*
      - \*
    * - 
      - jetty-client-9.4.6.v20170531.jar
      - jetty-client-9.4.15.v20190215.jar
      - \*
      - \*
      - \*
    * - 
      - \-
      - jetty-xml-9.4.15.v20190215.jar
      - \*
      - \*
      - \*
    * - JNA
      - jna-platform-4.1.0.jar
      - jna-platform-4.2.2.jar
      - \*
      - \*
      - \*
    * - Webbit
      - websocket-api-9.4.6.v20170531.jar
      - websocket-api-9.4.15.v20190215.jar
      - \*
      - \*
      - \*
    * - 
      - websocket-client-9.4.6.v20170531.jar
      - websocket-client-9.4.15.v20190215.jar
      - \*
      - \*
      - \*
    * - 
      - websocket-common-9.4.6.v20170531.jar
      - websocket-common-9.4.15.v20190215.jar
      - \*
      - \*
      - \*
    * - H2 Database Engine
      - h2-1.4.196-sources.jar
      - h2-1.4.199-sources.jar
      - \
      - \*
      - \*


[Step 5]
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""
``$YOUR_ECLIPSE_WTP_PROJECT/libsrc`` のソース格納用jarファイルを更新(削除して追加)してください。

.. tabularcolumns:: |p{0.25\linewidth}|p{0.30\linewidth}|p{0.30\linewidth}|p{0.05\linewidth}|p{0.05\linewidth}|p{0.05\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 25 30 30 5 5 5

    * - ライブラリ名
      - 削除ファイル
      - 追加ファイル
      - Non
      - MB3
      - JPA
    * - TERASOLUNA Server Framework for Java (5.x) Common Library
      - terasoluna-gfw-common-5.4.1.RELEASE-sources.jar
      - terasoluna-gfw-common-5.4.2.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - terasoluna-gfw-jodatime-5.4.1.RELEASE-sources.jar
      - terasoluna-gfw-jodatime-5.4.2.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - terasoluna-gfw-security-web-5.4.1.RELEASE-sources.jar
      - terasoluna-gfw-security-web-5.4.2.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - terasoluna-gfw-web-5.4.1.RELEASE-sources.jar
      - terasoluna-gfw-web-5.4.2.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - terasoluna-gfw-web-jsp-5.4.1.RELEASE-sources.jar
      - terasoluna-gfw-web-jsp-5.4.2.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - Spring Framework
      - spring-aop-4.3.14.RELEASE-sources.jar
      - spring-aop-4.3.23.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-aspects-4.3.14.RELEASE-sources.jar
      - spring-aspects-4.3.23.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-beans-4.3.14.RELEASE-sources.jar
      - spring-beans-4.3.23.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-context-4.3.14.RELEASE-sources.jar
      - spring-context-4.3.23.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-context-support-4.3.14.RELEASE-sources.jar
      - spring-context-support-4.3.23.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-core-4.3.14.RELEASE-sources.jar
      - spring-core-4.3.23.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-expression-4.3.14.RELEASE-sources.jar
      - spring-expression-4.3.23.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-jdbc-4.3.14.RELEASE-sources.jar
      - spring-jdbc-4.3.23.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-orm-4.3.14.RELEASE-sources.jar
      - spring-orm-4.3.23.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-tx-4.3.14.RELEASE-sources.jar
      - spring-tx-4.3.23.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-web-4.3.14.RELEASE-sources.jar
      - spring-web-4.3.23.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-webmvc-4.3.14.RELEASE-sources.jar
      - spring-webmvc-4.3.23.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - Spring Data Commons
      - spring-data-commons-1.13.7.RELEASE-sources.jar
      - spring-data-commons-1.13.20.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - Spring Security
      - spring-security-acl-4.2.4.RELEASE-sources.jar
      - spring-security-acl-4.2.12.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-security-config-4.2.4.RELEASE-sources.jar
      - spring-security-config-4.2.12.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-security-core-4.2.4.RELEASE-sources.jar
      - spring-security-core-4.2.12.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-security-taglibs-4.2.4.RELEASE-sources.jar
      - spring-security-taglibs-4.2.12.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-security-web-4.2.4.RELEASE-sources.jar
      - spring-security-web-4.2.12.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - Spring TestContext Framework
      - spring-test-4.3.14.RELEASE-sources.jar
      - spring-test-4.3.23.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - MyBatis3
      - mybatis-3.4.5-sources.jar
      - mybatis-3.4.6-sources.jar
      - \
      - \*
      - \
    * - MyBatis Spring
      - mybatis-spring-1.3.1-sources.jar
      - mybatis-spring-1.3.2-sources.jar
      - \
      - \*
      - \
    * - Spring Data JPA
      - spring-data-jpa-1.11.7.RELEASE-sources.jar
      - spring-data-jpa-1.11.20.RELEASE-sources.jar
      - \
      - \
      - \*
    * - Tiles
      - tiles-api-3.0.7-sources.jar
      - tiles-api-3.0.8-sources.jar
      - \*
      - \*
      - \*
    * - 
      - tiles-core-3.0.7-sources.jar
      - tiles-core-3.0.8-sources.jar
      - \*
      - \*
      - \*
    * - 
      - tiles-jsp-3.0.7-sources.jar
      - tiles-jsp-3.0.8-sources.jar
      - \*
      - \*
      - \*
    * - 
      - tiles-servlet-3.0.7-sources.jar
      - tiles-servlet-3.0.8-sources.jar
      - \*
      - \*
      - \*
    * - 
      - tiles-template-3.0.7-sources.jar
      - tiles-template-3.0.8-sources.jar
      - \*
      - \*
      - \*
    * - 
      - tiles-request-api-1.0.6-sources.jar
      - tiles-request-api-1.0.7-sources.jar
      - \*
      - \*
      - \*
    * - 
      - tiles-request-jsp-1.0.6-sources.jar
      - tiles-request-jsp-1.0.7-sources.jar
      - \*
      - \*
      - \*
    * - 
      - tiles-request-servlet-1.0.6-sources.jar
      - tiles-request-servlet-1.0.7-sources.jar
      - \*
      - \*
      - \*
    * - AspectJ
      - aspectjrt-1.8.10-sources.jar
      - aspectjrt-1.8.14-sources.jar
      - \*
      - \*
      - \*
    * - 
      - aspectjweaver-1.8.10-sources.jar
      - aspectjweaver-1.8.14-sources.jar
      - \*
      - \*
      - \*
    * - SLF4J
      - jcl-over-slf4j-1.7.25-sources.jar
      - jcl-over-slf4j-1.7.26-sources.jar
      - \*
      - \*
      - \*
    * - 
      - slf4j-api-1.7.25-sources.jar
      - slf4j-api-1.7.26-sources.jar
      - \*
      - \*
      - \*
    * - Jackson
      - jackson-annotations-2.8.0-sources.jar
      - 
      - \*
      - \*
      - \*
    * - 
      - jackson-core-2.8.10-sources.jar
      - jackson-core-2.8.11-sources.jar
      - \*
      - \*
      - \*
    * - 
      - jackson-databind-2.8.10-sources.jar
      - jackson-databind-2.8.11.3-sources.jar
      - \*
      - \*
      - \*
    * - 
      - jackson-datatype-joda-2.8.10-sources.jar
      - jackson-datatype-joda-2.8.11-sources.jar
      - \*
      - \*
      - \*
    * - 
      - jackson-datatype-jsr310-2.8.10-sources.jar
      - jackson-datatype-jsr310-2.8.11-sources.jar
      - \*
      - \*
      - \*
    * - Hibernate Validator
      - hibernate-validator-5.3.5.Final-sources.jar
      - hibernate-validator-5.3.6.Final-sources.jar
      - \*
      - \*
      - \*
    * - Jboss Logging
      - jboss-logging-3.3.1.Final-sources.jar
      - jboss-logging-3.3.2.Final-sources.jar
      - \*
      - \*
      - \*
    * - Apache Commons Pool2
      - commons-pool2-2.4.2-sources.jar
      - commons-pool2-2.4.3-sources.jar
      - \*
      - \*
      - \*
    * - Tomcat
      - tomcat-el-api-8.5.20-sources.jar
      - tomcat-el-api-8.5.40-sources.jar
      - \*
      - \*
      - \*
    * - 
      - tomcat-jsp-api-8.5.20-sources.jar
      - tomcat-jsp-api-8.5.40-sources.jar
      - \*
      - \*
      - \*
    * - 
      - tomcat-servlet-api-8.5.20-sources.jar
      - tomcat-servlet-api-8.5.40-sources.jar
      - \*
      - \*
      - \*
    * - Tomcat Embed El
      - tomcat-embed-el-8.5.20-sources.jar
      - tomcat-embed-el-8.5.40-sources.jar
      - \*
      - \*
      - \*
    * - Gson
      - gson-2.8.1-sources.jar
      - gson-2.8.5-sources.jar
      - \*
      - \*
      - \*
    * - Apache HTTPClient
      - httpclient-4.5.3-sources.jar
      - httpclient-4.5.8-sources.jar
      - \*
      - \*
      - \*
    * - 
      - httpcore-4.4.6-sources.jar
      - httpcore-4.4.11-sources.jar
      - \*
      - \*
      - \*
    * - 
      - httpmime-4.5.3-sources.jar
      - httpmime-4.5.8-sources.jar
      - \*
      - \*
      - \*
    * - Jetty
      - jetty-io-9.4.6.v20170531-sources.jar
      - jetty-io-9.4.15.v20190215-sources.jar
      - \*
      - \*
      - \*
    * - 
      - jetty-util-9.4.6.v20170531-sources.jar
      - jetty-util-9.4.15.v20190215-sources.jar
      - \*
      - \*
      - \*
    * - 
      - jetty-http-9.4.6.v20170531-sources.jar
      - jetty-http-9.4.15.v20190215-sources.jar
      - \*
      - \*
      - \*
    * - 
      - jetty-client-9.4.6.v20170531-sources.jar
      - jetty-client-9.4.15.v20190215-sources.jar
      - \*
      - \*
      - \*
    * - 
      - \-
      - jetty-xml-9.4.15.v20190215-sources.jar
      - \*
      - \*
      - \*
    * - JNA
      - jna-platform-4.1.0-sources.jar
      - jna-platform-4.2.2-sources.jar
      - \*
      - \*
      - \*
    * - Webbit
      - websocket-api-9.4.6.v20170531-sources.jar
      - websocket-api-9.4.15.v20190215-sources.jar
      - \*
      - \*
      - \*
    * - 
      - websocket-client-9.4.6.v20170531-sources.jar
      - websocket-client-9.4.15.v20190215-sources.jar
      - \*
      - \*
      - \*
    * - 
      - websocket-common-9.4.6.v20170531-sources.jar
      - websocket-common-9.4.15.v20190215-sources.jar
      - \*
      - \*
      - \*
    * - H2 Database Engine
      - h2-1.4.196-sources.jar
      - h2-1.4.199-sources.jar
      - \
      - \*
      - \*


[Step 6]
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

置換文字列を使用して、参照ライブラリを更新してください。

*  ``$YOUR_ECLIPSE_WTP_PROJECT/.classpath``
*  ``$YOUR_ECLIPSE_WTP_PROJECT/build.xml``

.. tabularcolumns:: |p{0.25\linewidth}|p{0.30\linewidth}|p{0.30\linewidth}|p{0.05\linewidth}|p{0.05\linewidth}|p{0.05\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 25 30 30 5 5 5

    * - ライブラリ名
      - 置換対象文字
      - 置換文字
      - Non
      - MB3
      - JPA
    * - TERASOLUNA Server Framework for Java (5.x) Common Library
      - terasoluna-gfw-common-5.4.1.RELEASE
      - terasoluna-gfw-common-5.4.2.RELEASE
      - \*
      - \*
      - \*
    * - 
      - terasoluna-gfw-jodatime-5.4.1.RELEASE
      - terasoluna-gfw-jodatime-5.4.2.RELEASE
      - \*
      - \*
      - \*
    * - 
      - terasoluna-gfw-security-web-5.4.1.RELEASE
      - terasoluna-gfw-security-web-5.4.2.RELEASE
      - \*
      - \*
      - \*
    * - 
      - terasoluna-gfw-web-5.4.1.RELEASE
      - terasoluna-gfw-web-5.4.2.RELEASE
      - \*
      - \*
      - \*
    * - 
      - terasoluna-gfw-web-jsp-5.4.1.RELEASE
      - terasoluna-gfw-web-jsp-5.4.2.RELEASE
      - \*
      - \*
      - \*
    * - Spring Framework
      - spring-aop-4.3.14.RELEASE
      - spring-aop-4.3.23.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-aspects-4.3.14.RELEASE
      - spring-aspects-4.3.23.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-beans-4.3.14.RELEASE
      - spring-beans-4.3.23.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-context-4.3.14.RELEASE
      - spring-context-4.3.23.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-context-support-4.3.14.RELEASE
      - spring-context-support-4.3.23.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-core-4.3.14.RELEASE
      - spring-core-4.3.23.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-expression-4.3.14.RELEASE
      - spring-expression-4.3.23.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-jdbc-4.3.14.RELEASE
      - spring-jdbc-4.3.23.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-orm-4.3.14.RELEASE
      - spring-orm-4.3.23.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-tx-4.3.14.RELEASE
      - spring-tx-4.3.23.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-web-4.3.14.RELEASE
      - spring-web-4.3.23.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-webmvc-4.3.14.RELEASE
      - spring-webmvc-4.3.23.RELEASE
      - \*
      - \*
      - \*
    * - Spring Data Commons
      - spring-data-commons-1.13.7.RELEASE
      - spring-data-commons-1.13.20.RELEASE.jar
      - \*
      - \*
      - \*
    * - Spring Security
      - spring-security-acl-4.2.4.RELEASE
      - spring-security-acl-4.2.12.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-security-config-4.2.4.RELEASE
      - spring-security-config-4.2.12.RELEAS.jar
      - \*
      - \*
      - \*
    * - 
      - spring-security-core-4.2.4.RELEASE
      - spring-security-core-4.2.12.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-security-taglibs-4.2.4.RELEASE
      - spring-security-taglibs-4.2.12.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-security-web-4.2.4.RELEASE
      - spring-security-web-4.2.12.RELEASE
      - \*
      - \*
      - \*
    * - Spring TestContext Framework
      - spring-test-4.3.14.RELEASE
      - spring-test-4.3.23.RELEASE
      - \*
      - \*
      - \*
    * - MyBatis3
      - mybatis-3.4.5
      - mybatis-3.4.6
      - \
      - \*
      - \
    * - MyBatis Spring
      - mybatis-spring-1.3.1
      - mybatis-spring-1.3.2
      - \
      - \*
      - \
    * - Spring Data JPA
      - spring-data-jpa-1.11.7.RELEASE
      - spring-data-jpa-1.11.20.RELEASE
      - \
      - \
      - \*
    * - Tiles
      - tiles-api-3.0.7
      - tiles-api-3.0.8
      - \*
      - \*
      - \*
    * - 
      - tiles-core-3.0.7
      - tiles-core-3.0.8
      - \*
      - \*
      - \*
    * - 
      - tiles-jsp-3.0.7
      - tiles-jsp-3.0.8
      - \*
      - \*
      - \*
    * - 
      - tiles-servlet-3.0.7
      - tiles-servlet-3.0.8
      - \*
      - \*
      - \*
    * - 
      - tiles-template-3.0.7
      - tiles-template-3.0.8
      - \*
      - \*
      - \*
    * - 
      - tiles-request-api-1.0.6
      - tiles-request-api-1.0.7
      - \*
      - \*
      - \*
    * - 
      - tiles-request-jsp-1.0.6
      - tiles-request-jsp-1.0.7
      - \*
      - \*
      - \*
    * - 
      - tiles-request-servlet-1.0.6
      - tiles-request-servlet-1.0.7
      - \*
      - \*
      - \*
    * - AspectJ
      - aspectjrt-1.8.10
      - aspectjrt-1.8.14
      - \*
      - \*
      - \*
    * - 
      - aspectjweaver-1.8.10
      - aspectjweaver-1.8.14
      - \*
      - \*
      - \*
    * - SLF4J
      - jcl-over-slf4j-1.7.25
      - jcl-over-slf4j-1.7.26
      - \*
      - \*
      - \*
    * - 
      - slf4j-api-1.7.25
      - slf4j-api-1.7.26
      - \*
      - \*
      - \*
    * - 
      - jackson-core-2.8.10
      - jackson-core-2.8.11
      - \*
      - \*
      - \*
    * - 
      - jackson-databind-2.8.10
      - jackson-databind-2.8.11.3
      - \*
      - \*
      - \*
    * - 
      - jackson-datatype-joda-2.8.10
      - jackson-datatype-joda-2.8.11
      - \*
      - \*
      - \*
    * - 
      - jackson-datatype-jsr310-2.8.10
      - jackson-datatype-jsr310-2.8.11
      - \*
      - \*
      - \*
    * - Hibernate Validator
      - hibernate-validator-5.3.5.Final
      - hibernate-validator-5.3.6.Final
      - \*
      - \*
      - \*
    * - Jboss Logging
      - jboss-logging-3.3.1.Final
      - jboss-logging-3.3.2.Final
      - \*
      - \*
      - \*
    * - Apache Commons Logging
      - commons-logging-1.2
      - -
      - \*
      - \*
      - \*
    * - Apache Commons Pool2
      - commons-pool2-2.4.2
      - commons-pool2-2.4.3
      - \*
      - \*
      - \*
    * - Joda Time
      - joda-time-2.9.9
      - 
      - \*
      - \*
      - \*
    * - Tomcat
      - tomcat-el-api-8.5.20
      - tomcat-el-api-8.5.40
      - \*
      - \*
      - \*
    * - 
      - tomcat-jsp-api-8.5.20
      - tomcat-jsp-api-8.5.40
      - \*
      - \*
      - \*
    * - 
      - tomcat-servlet-api-8.5.20
      - tomcat-servlet-api-8.5.40
      - \*
      - \*
      - \*
    * - Tomcat Embed El
      - tomcat-embed-el-8.5.20
      - tomcat-embed-el-8.5.40
      - \*
      - \*
      - \*
    * - Gson
      - gson-2.8.1
      - gson-2.8.5
      - \*
      - \*
      - \*
    * - Apache HTTPClient
      - httpclient-4.5.3
      - httpclient-4.5.8
      - \*
      - \*
      - \*
    * - 
      - httpcore-4.4.6
      - httpcore-4.4.11
      - \*
      - \*
      - \*
    * - 
      - httpmime-4.5.3
      - httpmime-4.5.8
      - \*
      - \*
      - \*
    * - Jetty
      - jetty-io-9.4.6.v20170531
      - jetty-io-9.4.15.v20190215
      - \*
      - \*
      - \*
    * - 
      - jetty-util-9.4.6.v20170531
      - jetty-util-9.4.15.v20190215
      - \*
      - \*
      - \*
    * - 
      - jetty-http-9.4.6.v20170531
      - jetty-http-9.4.15.v20190215
      - \*
      - \*
      - \*
    * - 
      - jetty-client-9.4.6.v20170531
      - jetty-client-9.4.15.v20190215
      - \*
      - \*
      - \*
    * - 
      - \-
      - jetty-xml-9.4.15.v20190215
      - \*
      - \*
      - \*
    * - JNA
      - jna-platform-4.1.0
      - jna-platform-4.2.2
      - \*
      - \*
      - \*
    * - Webbit
      - websocket-api-9.4.6.v20170531
      - websocket-api-9.4.15.v20190215
      - \*
      - \*
      - \*
    * - 
      - websocket-client-9.4.6.v20170531
      - websocket-client-9.4.15.v20190215
      - \*
      - \*
      - \*
    * - 
      - websocket-common-9.4.6.v20170531
      - websocket-common-9.4.15.v20190215
      - \*
      - \*
      - \*
    * - H2 Database Engine
      - h2-1.4.196-sources.jar
      - h2-1.4.199-sources.jar
      - \
      - \*
      - \*
