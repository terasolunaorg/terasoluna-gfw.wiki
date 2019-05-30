5.4.1から5.5.1への移行ガイド
=====================================

.. only:: html

 .. contents:: 目次
    :depth: 2
    :local:

5.5.1での主な変更点
--------------------

5.5.1での主な変更点は以下の通りです。


* 依存関係の管理をSpring Bootが提供するspring-boot-dependenciesで行うよう変更
* Java SE 7がサポート対象外となり、新規にJava SE 11のサポートを開始
* Spring Frameworkを5.1.4へ更新
* Spring Securityを5.1.3へ更新
* MyBatisを3.5.0へ更新
* Hibernate ORMを5.3.7へ更新
* Hibernate Validatorを6.0.14へ更新(Bean Validationが1.1から2.0に更新)
* Dozerを6.4.1へ更新
* 共通ライブラリの仕様を一部変更
* ブランクプロジェクトの変更

.. migration_overview_5.5.1_spring_io:
.. migration_overview_5.5.1_java_support
.. migration_overview_5.5.1_spring_fw:
.. migration_overview_5.5.1_spring_security:
.. migration_overview_5.5.1_mybatis:
.. migration_overview_5.5.1_hibernate:
.. migration_overview_5.5.1_hibernate_validator:
.. migration_overview_5.5.1_dozer:
.. migration_overview_5.5.1_gfw_function:
.. migration_overview_5.5.1_blank:



.. _migration_overview_5.5.1_spring_io:

依存関係の管理をSpring Bootが提供するspring-boot-dependenciesで行うよう変更
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
依存関係の管理をSpring IO Platformから、Spring Bootが提供するspring-boot-dependenciesで行うよう変更しました。
spring-boot-dependenciesは2.1.2.RELEASEを利用します。

 .. note::

    依存関係の管理をspring-boot-dependenciesに変更したことで一部のライブラリのバージョンが管理されなくなりました。
    バージョンが管理されなくなったライブラリの内、TERASOLUNA Server Framework for Javaで使用しているものは、共通ライブラリで管理を行うように変更しました。

    spring-boot-dependencies及び、共通ライブラリで管理されていないライブラリは、プロジェクトごとに独自に管理を行う必要があります。
    \ `Spring Bootのリファレンス <https://docs.spring.io/spring-boot/docs/2.1.2.RELEASE/reference/htmlsingle/#appendix-dependency-versions>`_\と
    \ `共通ライブラリで使用するOSSの一覧 <https://terasolunaorg.github.io/guideline/5.5.1.RELEASE/ja/Overview/FrameworkStack.html#oss>`_\を参照し、管理が必要なライブラリを確認してください。


.. _migration_overview_5.5.1_java_support:

Java SE 7をサポート対象外とし、新規にJava SE 11のサポートを開始
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Java SE 7をサポート対象外とし、互換性を考慮しなくなりました。
また、新規にJava SE 11のサポートを開始しました。

.. note::

    開発ガイドラインの\ `Java SE 8からJava SE 11までの主要な変更点 <http://terasolunaorg.github.io/guideline/5.5.1.RELEASE/ja/Appendix/Java11Changes.html>`_\で、
    開発ガイドラインに関連のあるJava SE 9以降の主要な変更点について解説をしています。

    Java SE 8からJava SE 11に移行を行う場合は参照してください。


.. _migration_overview_5.5.1_spring_fw:

Spring Frameworkを5.1.4へ更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.5.1から、Spring Framework 5.1.4.RELEASEへ更新しました。


.. _migration_overview_5.5.1_spring_security:

Spring Securityを5.1.3へ更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.5.1から、Spring Security 5.1.3.RELEASEへ更新しました。


.. _migration_overview_5.5.1_mybatis:

MyBatisを3.5.0へ更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.5.1から、MyBatis 3.5.0へ更新しました。この更新にあわせて、MyBatis Springを2.0.0へ更新しました。


.. _migration_overview_5.5.1_hibernate:

Hibernate ORMを5.3.7へ更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.5.1から、Hibernate ORM 5.3.7.Finalへ更新しました。


.. _migration_overview_5.5.1_hibernate_validator:

Hibernate Validatorを6.0.14へ更新(Bean Validationが1.1から2.0に更新)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.5.1から、Hibernate Validator 6.0.14.Final(Bean Validation 2.0)へ更新しました。


.. _migration_overview_5.5.1_dozer:

Dozerを6.4.1へ更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.5.1から、Dozer 6.4.1へ更新しました。


.. _migration_overview_5.5.1_gfw_function:

共通ライブラリの仕様を一部変更
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.5.1から、共通ライブラリの一部仕様の変更と機能の追加を行いました。

* [\ `#11 <https://github.com/terasolunaorg/terasoluna-gfw/issues/11>`_\] SimpleI18nCodeList is not reloadble

* [\ `#363 <https://github.com/terasolunaorg/terasoluna-gfw/issues/363>`_\] Support fallback language at SimpleI18nCodeList

* [\ `#736 <https://github.com/terasolunaorg/terasoluna-gfw/issues/736>`_\ ] Fix inappropriate dependency on terasoluna-gfw-jodatime

* [\ `#757 <https://github.com/terasolunaorg/terasoluna-gfw/issues/757>`_\ ] f:query and f:u not work correctly on Spring Framework 5

* [\ `#761 <https://github.com/terasolunaorg/terasoluna-gfw/issues/761>`_\ ] Suggest to add constraint annotation that validate a byte size range

* [\ `#803 <https://github.com/terasolunaorg/terasoluna-gfw/issues/803>`_\] Resolve a locale using LocaleContextHolder on AbstractI18nCodeList.asMap

* [\ `#858 <https://github.com/terasolunaorg/terasoluna-gfw/issues/858>`_\ ] Apply Spring Boot Dependencies 2.1

* [\ `#859 <https://github.com/terasolunaorg/terasoluna-gfw/issues/859>`_\ ] Apply MyBatis 3.5.0 

* [\ `#862 <https://github.com/terasolunaorg/terasoluna-gfw/issues/862>`_\ ] Update Google Guava to 27.0.1-jre

* [\ `#868 <https://github.com/terasolunaorg/terasoluna-gfw/issues/868>`_\ ] Update spring-security-oauth2 to 2.2.4.RELEASE

* [\ `#877 <https://github.com/terasolunaorg/terasoluna-gfw/issues/877>`_\ ] @ExistInCodeList support Number for NumberRangeCodeList

5.5.1から、バグ修正に伴い共通ライブラリの一部仕様を変更しました。

* [\ `#796 <https://github.com/terasolunaorg/terasoluna-gfw/issues/796>`_\] Can't validate SimpleI18nCodelist by @ExsitInCodeList

* [\ `#809 <https://github.com/terasolunaorg/terasoluna-gfw/issues/809>`_\ ] JdbcCodeList improperly updates the code list map already registered in request

.. _migration_overview_5.5.1_blank:

ブランクプロジェクトの変更
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.5.1から、ブランクプロジェクトの一部設定ファイルを変更しました。

* [\ `single#312 <https://github.com/terasolunaorg/terasoluna-gfw-web-blank/issues/312>`_\ ]
  [\ `multi#348 <https://github.com/terasolunaorg/terasoluna-gfw-web-multi-blank/issues/348>`_\ ] Improve mvc:exclude-mapping Definition of interceptors in spring-mvc.xml for security

* [\ `single#357 <https://github.com/terasolunaorg/terasoluna-gfw-web-blank/issues/357>`_\ ]
  [\ `multi#457 <https://github.com/terasolunaorg/terasoluna-gfw-web-multi-blank/issues/457>`_\ ] Remove A Definition referring to Sonatype Nexus Snapshots

* [\ `single#370 <https://github.com/terasolunaorg/terasoluna-gfw-web-blank/issues/370>`_\ ]
  [\ `multi#424 <https://github.com/terasolunaorg/terasoluna-gfw-web-multi-blank/issues/424>`_\ ] Change password encoder for bcrypt to pbkdf2

* [\ `single#393 <https://github.com/terasolunaorg/terasoluna-gfw-web-blank/issues/393>`_\ ]
  [\ `multi#443 <https://github.com/terasolunaorg/terasoluna-gfw-web-multi-blank/issues/443>`_\ ] Apply @ByteSize

* [\ `single#396 <https://github.com/terasolunaorg/terasoluna-gfw-web-blank/issues/396>`_\ ]
  [\ `multi#445 <https://github.com/terasolunaorg/terasoluna-gfw-web-multi-blank/issues/445>`_\ ] Update JDBC driver

5.4.1から5.5.1への移行手順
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
    * - 2.
      - Java SE 7からJava SE 8への移行
      - **Required by case**
      - **Required by case**
      - **Required by case**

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
    * - 3.
      - `SimpleI18nCodeList` のロケール解決方法を改善
      - **Required by case**
      - **Required by case**
      - **Required by case**
    * - 4.
      - `ReloadableCodeList` のイミュータブル対応に伴う `CodeListInterceptor` の仕様変更
      - **Required by case**
      - **Required by case**
      - **Required by case**
    * - 5.
      - TraceLoggingInterceptorでwarnHandlingNanosを設定する方法の修正
      - **Required by case**
      - **Required by case**
      - **Required by case**
    * - 6.
      - Spring Framework 5でのクエリ文字のエンコーディングの仕様変更に伴う `f:query()` と `f:u()` の変更
      - **Required by case**
      - **Required by case**
      - **Required by case**
    * - 7.
      - 共通ライブラリ使用時に不要な依存性が引き込まれてしまうバグ解消に伴う修正
      - **Required by case**
      - **Required by case**
      - **Required by case**
    * - 8.
      - Apache POIバージョンアップに伴う対応
      - **Required by case**
      - **Required by case**
      - **Required by case**
    * - 9.
      - Guavaのバージョンアップに伴う対応
      - **Required by case**
      - **Required by case**
      - **Required by case**
    * - 10.
      - `terasoluna-gfw-common` に新規コードリスト `SimpleReloadableI18nCodeList` を追加
      - **Optional**
      - **Optional**
      - **Optional**
    * - 11.
      - `@ExistInCodeList` で `Number` 型をサポートするよう改善
      - **Optional**
      - **Optional**
      - **Optional**
    * - 12.
      - 独自カスタマイズした `CodeList` の定義方法の修正
      - **Optional**
      - **Optional**
      - **Optional**
    * - 13.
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
    * - 14.
      - HTMLファイルにインターセプターが適用されないことへの対応
      - **Required**
      - **Required**
      - **Required**
    * - 15.
      - 推奨するPasswordEncoder（アルゴリズム）の変更
      - **Optional**
      - **Optional**
      - **Optional**
    * - 16.
      - パスワードの照合に複数のPasswordEncoderを利用するための変更
      - **Optional**
      - **Optional**
      - **Optional**
    * - 17.
      - 非推奨アルゴリズムのPasswordEncoderが廃止されたことに伴う修正
      - **Optional**
      - **Optional**
      - **Optional**
    * - 18.
      - JMSに関連するBean定義の記載ファイル変更に伴う修正
      - **Optional**
      - **Optional**
      - **Optional**
    * - 19.
      - JDBCドライバーのバージョンの変更
      - **Optional**
      - **Optional**
      - -
    * - 20.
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
    * - 21.
      - iTextのサポート終了に伴う対応
      - **Required by case**
      - **Required by case**
      - **Required by case**
    * - 22.
      - Spring Framework 5よりJasperReportsがサポート対象外となったことに伴う対応
      - **Required by case**
      - **Required by case**
      - **Required by case**
    * - 23.
      - Spring Data 2.0 でのCrudRepositoryのメソッドシグネチャ変更に伴う修正
      - **Required by case**
      - **Required by case**
      - **Required by case**
    * - 24.
      - 非推奨アルゴリズムのAbstractExcelViewが廃止されたことに伴う修正
      - **Required by case**
      - **Required by case**
      - **Required by case**
    * - 25.
      - Spring Framework 5よりSpELにnull-safetyの機能が追加されたことに伴う対応
      - **Required by case**
      - **Required by case**
      - **Required by case**
    * - 26.
      - Spring Framework 5.0.0より、Spring JMSの動作にJMS 2.0のAPIが必要になったことに伴う対応
      - **Required by case**
      - **Required by case**
      - **Required by case**
    * - 27.
      - アップロードファイルのサイズ超過時に発生する例外が詳細化されたことに伴う修正
      - **Optional**
      - **Optional**
      - **Optional**
    * - 28.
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
    * - 29.
      - Spring SecurityのBase64クラスが非推奨になったことに伴う修正
      - **Required by case**
      - **Required by case**
      - **Required by case**
    * - 30.
      - リダイレクトURIのホワイトリストチェックの仕様が変更されたことへの対応
      - **Required by case**
      - **Required by case**
      - **Required by case**
    * - 31.
      - セキュリティヘッダが書き込まれるタイミングが変更されたことに伴う対応
      - **Required by case**
      - **Required by case**
      - **Required by case**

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
    * - 32.
      - Hibernate 5.2.12より関連Entityのロードタイミングが改善されたことへの対応
      - **Required by case**
      - **Required by case**
      - **Required by case**
    * - 33.
      - PostgreSQLを使用する際にnowait句が付加されない不具合がHibernate 5.2.1より解消されたことに伴う対応
      - **Required by case**
      - **Required by case**
      - **Required by case**
    * - 34.
      - Hibernate 5.2.11において、不完全なQuery(JPQL)が実行されてしまうバグが修正されたことへの対応
      - **Required by case**
      - **Required by case**
      - **Required by case**

**[Hibernate Validator]**

.. tabularcolumns:: |p{0.10\linewidth}|p{0.30\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 10 45 15 15 15

    * - ステップ
      - 手順
      - MavenMultiple Projects
      - MavenSingle Project
      - EclipseWTP Project
    * - 35.
      - 一部のHibernate Validatorの独自アノテーションがBean Validation 2.0より標準で提供されるようになったことへの対応
      - **Required by case**
      - **Required by case**
      - **Required by case**
    * - 36.
      - Bean Validation 2.0より標準でコレクション内の値の入力チェックが可能になったことへの対応
      - **Required by case**
      - **Required by case**
      - **Required by case**
    * - 37.
      - Bean Validation 2.0より標準で一つのフィールドに同じアノテーションを複数指定できるようになったことへの対応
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
    * - 38.
      - Dozerバージョンアップに伴う対応
      - **Required**
      - **Required**
      - **Required**
    * - 39.
      - マッピング定義XMLファイルの解析にJAXBが使われるようになったことに伴う対応
      - **Required by case**
      - **Required by case**
      - **Required by case**
    * - 40.
      - 単方向マッピングのバグが修正されたことに伴う対応
      - **Required by case**
      - **Required by case**
      - **Required by case**
    * - 41.
      - JSR-310 Date and Time APIが提供する一部のクラスのマッピングがサポートされたことに伴う対応
      - **Optional**
      - **Optional**
      - **Optional**
    * - 41.
      - Collection<T>を使用したBean間のマッピングに関する記載の削除に伴う対応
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
      - 5.4.1.RELEASE
      - **5.5.1.RELEASE**
      -
    * - Spring Framework
      - 4.3.14.RELEASE
      - **5.1.4.RELEASE**
      -
    * - Spring Data
      - 1.13.7.RELEASE
      - **2.1.4.RELEASE**
      -
    * - Spring Security
      - 4.2.4.RELEASE
      - **5.1.3.RELEASE**
      -
    * - Spring Security OAuth2
      - 2.0.14.RELEASE
      - **2.2.4.RELEASE**
      -
    * - MyBatis3
      - 3.4.5
      - **3.5.0**
      -
    * - MyBatis Spring
      - 1.3.1
      - **2.0.0**
      -
    * - Hibernate ORM
      - 5.0.12.Final
      - **5.3.7.Final**
      -
    * - Hibernate Validator
      - 5.3.5.Final
      - **6.0.14.Final**
      -
    * - Jackson
      - 2.8.10
      - **2.9.8**
      -
    * - Dozer
      - 5.5.1
      - **6.4.1**
      -
    * - Joda Time
      - 2.9.9
      - **2.10.1**
      -
    * - OpenPDF
      - \-
      - **1.0.5**
      - Added
    * - Apache POI
      - 3.15
      - **3.17**
      -
    * - Apache HttpClient
      - 4.5.3
      - **4.5.6**
      -
    * - Guava
      - 20
      - **27.0.1-jre**
      -
    * - Lombok
      - 1.16.18
      - **1.18.4**
      -

**[手順が必要なケース]**

この手順の適用は必須です。


[Step 1-1] Maven Multiple Projectsを利用している場合
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

この更新手順は、`mvn archetype <https://github.com/terasolunaorg/terasoluna-gfw-web-multi-blank>`__
を使用して作成したプロジェクト向けです。

親プロジェクトのpomファイルの ``version`` を ``5.5.1.RELEASE`` に修正してください。

* (``$YOUR_MULTIPLE_PROJECT_ROOT/pom.xml``)

.. code-block:: xml

    <!-- omitted -->
    <parent>
        <groupId>org.terasoluna.gfw</groupId>
        <artifactId>terasoluna-gfw-parent</artifactId>
        <version>5.5.1.RELEASE</version>                    <!-- ### 修正箇所 ### -->
    </parent>
    <!-- omitted -->


[Step 1-2] Maven Single Projectを利用している場合
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

この更新手順は、`mvn archetype <https://github.com/terasolunaorg/terasoluna-gfw-web-blank>`__
を使用して作成したプロジェクト、又は `release site <https://github.com/terasolunaorg/terasoluna-gfw-web-blank/releases/>`_
からダウンロードしたプロジェクト向けです。

プロジェクトのpomファイルの ``version`` を ``5.5.1.RELEASE`` にしてください。

*  (``$YOUR_SINGLE_PROJECT/pom.xml``)

.. code-block:: xml

    <!-- omitted -->
    <parent>
        <groupId>org.terasoluna.gfw</groupId>
        <artifactId>terasoluna-gfw-parent</artifactId>
        <version>5.5.1.RELEASE</version>                    <!-- ### 修正箇所 ### -->
    </parent>
    <!-- omitted -->


[Step 2] Java SE 7からJava SE 8への移行
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

TERASOLUNA Server Framework for Java 5.5.1からJava SE 7がサポート対象外となったため、Java SE 8への移行を行ってください。

**[手順が必要なケース]**

実行環境でJava 7を利用している場合、この手順は必須です。

**[修正方法]**

実行環境で利用するJavaをJava 8に変更してください。

また、アプリケーションをJava SE 8へ移行するため、以下の手順を実施してください。

pomファイルのプロパティを修正し、利用するJavaのバージョンを変更してください。

.. code-block:: xml

    <properties>
        <!-- omitted -->
        <java-version>1.8</java-version> <!-- ### 修正箇所 ### -->
    </properties>


Java SE 7とJava SE 8には非互換が存在するため、影響の有無を確認し、適宜修正を行ってください。
非互換性の詳細は\ `Java SE 8とJava SE 7の非互換性 <https://www.oracle.com/technetwork/jp/java/javase/overview/8-compatibility-guide-2156366-ja.html#A999198>`_\を参照してください。

**[備考]**

サポート対象外ですが、ソースコードをJava SE 7互換でコンパイルする必要がある場合は、\`` java-version``\を\ ``1.7``\のままにします。
この場合、Java SE 8に依存する一部の機能が使用できなくなる他、Java SE 8との非互換性により意図しない動作をする可能性があります。
必ず十分な動作検証を行い、問題がないことを確認してください。

[Step 3] `SimpleI18nCodeList` のロケール解決方法を改善
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

`SimpleI18nCodeList` のロケール解決における仕様を以下の通り変更しました。
新規に追加された `SimpleIReloadable18nCodeList` も同様の実装となります。

* `CodeListInterceptor` におけるロケール解決を廃止し、 `SimpleI18nCodeList` にロケール解決の仕組みを導入しました。
* `SimpleI18nCodeList#asMap()` メソッドに `LocaleResolver` （国際化対応）に準拠したロケール解決の仕組みを導入しました。
* 指定されたロケールのコードリストが存在しない場合に適切なロケールにフォールバックする仕組みを導入しました。

**CodeListInterceptorにおけるロケール解決を廃止し、SimpleI18nCodeList にロケール解決の仕組みを導入**

`CodeListInterceptor` におけるロケール解決を廃止し、 `SimpleI18nCodeList` にロケール解決の仕組みを導入しました。

従来はJSPでリクエストスコープから `SimpleI18nCodeList` を取得する場合は適切にロケール解決が行われましたが、
`Controller` 等で取得する場合やJSPでBeanとして取得する場合には独自にロケール解決を行う必要がありました。

この変更により、どの場合でも同じルールに基づき適切なロケールのコードリストを取得することが可能になりました。
ただし、今まで `CodeListInterceptor` の `fallbackTo` プロパティでフォールバックロケールを指定していた場合は、 `SimpleI18nCodeList` ごとに指定する必要があります。

**SimpleI18nCodeList#asMap()メソッドにLocaleResolver（国際化対応）に準拠したロケール解決の仕組みを導入**

`SimpleI18nCodeList#asMap()` メソッドでSpringで提供される `LocaleContextHolder` を利用することで、
\ `LocaleResolver <http://terasolunaorg.github.io/guideline/5.5.1.RELEASE/ja/ArchitectureInDetail/WebApplicationDetail/Internationalization.html#locale>`_\に準拠したロケールのコードリストを取得できるようになりました。

従来の `asMap()` メソッドでは `Locale#getDefault` によりJVMのデフォルトロケールのコードリストを取得していましたが、
これは `LocaleResolver` で提供されるリクエストのロケールと乖離することがありました。
これにより、例えば `asMap()` メソッドを利用する `@ExistInCodeList` では、入力値が `SimpleI18nCodeList` に存在するかどうかチェックすることができませんでした。

この変更により、独自にロケール解決を行っていた箇所は、 `asMap()` メソッドを利用することで代替することが可能となります。
また、@ExistInCodeListでSimpleI18nCodeListの存在チェックが可能になりました。

**指定されたロケールのコードリストが存在しない場合に適切なロケールにフォールバックする仕組みを導入**

従来の `SimpleI18nCodeList` では、言語のみのロケールと国と言語のロケールが別々に認識されていたため、
例えば英語圏で使用する場合は言語のみのenと国と言語のen_US、en_BRなど使用される可能性のあるロケールを列挙する必要があり、設定が煩雑でした。
また、列挙から漏れたロケールはコードリストが取得できず、本番環境や開発の後工程で設定不足が露見しやすい仕様でした。

これを解決するため、指定されたロケールに対応するコードリストがない場合は適切なロケールにフォールバックする仕組みを導入しました。

* 国と言語のロケールに該当しない場合、言語のみのロケールにフォールバックする
* 言語のみのロケールに該当しない場合、デフォルトロケールにフォールバックする

デフォルトロケールは `fallbackTo` プロパティで指定することができ、指定がない場合はJVMのデフォルトロケールが採用されます。
デフォルトロケールか、これに対応する言語のみのロケールのコードリストが定義されていない場合、アプリケーション起動時にエラーとなります。

この変更により、ロケールに対応するコードリストの設定が簡潔となり、設定不足によりコードリストが取得できないことが無くなりました。
ただし、設定されていないロケールが指定された場合に意図的にコードリストを取得していなかったアプリケーションでは、コードリストが取得できるよう変更されますので、ご注意ください。

**[手順が必要なケース]**

`SimpleI18nCodeList` を利用している場合、以下のケースに当てはまるか確認を行ってください。

次のケースと一致する場合、この手順の適用は必須です。

*  `CodeListInterceptor` の `fallbackTo` プロパティでフォールバックロケールを指定している場合。
* `SimpleI18nCodeList` の `asMap()` メソッドを用いてJVMのデフォルトロケールを取得している場合。
* アプリケーション起動時にエラーとなり、ログにエラーメッセージ \ ``"No codelist found for fallback locale 'ロケール', it must be defined."``\ が表示される。

以下のいずれかのケースと一致する場合、この手順の適用は任意ですが修正を行うことを推奨します。

* `SimpleI18nCodeList` の入力チェックを独自に実装している場合。
* 特定の言語に対応するために、言語のみのロケールと国と言語のロケールのコードリストを定義している場合。
* 指定されたロケールのコードリストが存在しないとき、JVMのデフォルトロケール以外にフォールバックしたい場合。
* JVMのデフォルトロケールが、`LocaleResolver` のデフォルトロケールと一致しない場合。


**[修正方法]**

[ `CodeListInterceptor` の `fallbackTo` プロパティでフォールバックロケールを指定している場合]

`spring-mvc.xml` に設定している `CodeListInterceptor` から `fallbackTo` プロパティを削除してください。

* `spring-mvc.xml` の定義例

.. code-block:: xml

  <mvc:interceptors>
      <mvc:interceptor>
          <mvc:mapping path="/**" />
          <bean class="org.terasoluna.gfw.web.codelist.CodeListInterceptor">
              <property name="codeListIdPattern" value="CL_.+" />
              <property name="fallbackTo" value="ja" /> <!-- ### 削除箇所 ### -->
          </bean>
      </mvc:interceptor>

  <!-- omitted -->

  </mvc:interceptors>


`CodeListInterceptor` の対象になっていた `SimpleI18nCodeList` に対して、`fallbackTo` プロパティを設定してください。
設定するロケールは `CodeListInterceptor` に設定されていたものと同じになります。
**また、 fallbackToプロパティに設定したロケールのコードリストを必ず設定するようにしてください。**

* コードリストのbean定義例

.. code-block:: xml

    <bean id="CL_I18N_PRICE"
        class="org.terasoluna.gfw.common.codelist.i18n.SimpleI18nCodeList">
        <property name="rowsByCodeList">
            <util:map>
                <entry key="ja" value-ref="(ja用CodeListのID)" />
                <entry key="en" value-ref="(en用CodeListのID)" />
            </util:map>
        </property>
        <property name="fallbackTo" value="ja" /> <!-- ### 追加箇所 ### -->
    </bean>

[ `SimpleI18nCodeList` の `asMap()` メソッドを用いてJVMのデフォルトロケールを取得している場合]

`asMap()` メソッドを呼び出した際のコードリストのロケールがJVMのデフォルトロケールから変更されました。
この仕様変更による影響がある場合は、適宜 `asMap(Locale)` メソッドに置き換えを行ってください。

[アプリケーション起動時にエラーとなり、ログにエラーメッセージ \ ``"No codelist found for fallback locale 'ロケール', it must be defined."``\ が表示される]

このエラーはデフォルトのロケールに対応するコードリストが設定されていない場合に発生します。
`SimpleI18nCodeList` にエラーメッセージに表示されたロケールでコードリストを設定してください。

[ `SimpleI18nCodeList` の入力チェックを独自に実装している場合]

`@ExixtInCodeList` による存在チェックでは `asMap()` メソッドを使用してコードリストを取得するため、今回の変更により正常にリクエストに対応するロケールのコードリストを取得するようになりました。
今までの不具合により別の手段で存在チェックを行っていた場合は、`@ExixtInCodeList` によるチェックに置き換えることで `SimpleI18nCodeList` の仕様変更に対応したチェックを行うことが可能です。

`@ExistInCodeList` の実装方法については\ `コードリストを用いたコード値の入力チェック <http://terasolunaorg.github.io/guideline/5.5.1.RELEASE/ja/ArchitectureInDetail/WebApplicationDetail/Codelist.html#codelist-i18ncodelst-java-implement>`_\を参照してください。

[特定の言語に対応するために、言語のみのロケールと国と言語のロケールのコードリストを定義している場合]

言語とコードリストが一対一で対応しており、言語のみのロケールと国と言語のロケールの設定が同じであれば、言語のみのロケールに統一して国と言語のロケールの設定を削除してください。
**国ごとの方言を意識して複数のコードリストを用意している場合は、間違って削除しないよう注意してください。**

* コードリストのbean定義例

.. code-block:: xml

    <bean id="CL_I18N_PRICE"
        class="org.terasoluna.gfw.common.codelist.i18n.SimpleI18nCodeList">
        <property name="rowsByCodeList">
            <util:map>
                <entry key="ja" value-ref="(ja用CodeListのID)" />
                <entry key="ja_JP" value-ref="(ja用CodeListのID)" /> <!-- ### 削除箇所 ### -->
                <entry key="en" value-ref="(en用CodeListのID)" />
                <entry key="en_US" value-ref="(en用CodeListのID)" /> <!-- ### 削除箇所 ### -->
                <entry key="en_BR" value-ref="(en用CodeListのID)" /> <!-- ### 削除箇所 ### -->
            </util:map>
        </property>
    </bean>

[指定されたロケールのコードリストが存在しないとき、JVMのデフォルトロケール以外にフォールバックしたい場合]

`SimpleI18nCodeList` に `fallbackTo` プロパティを指定し、デフォルトのロケールの設定を行ってください。

.. code-block:: xml

    <bean id="CL_I18N_PRICE"
        class="org.terasoluna.gfw.common.codelist.i18n.SimpleI18nCodeList">
        <property name="rowsByCodeList">
            <util:map>
                <entry key="en" value-ref="(en用CodeListのID)" />
                <entry key="ja" value-ref="(ja用CodeListのID)" />
            </util:map>
        </property>
        <property name="fallbackTo" value="en" /> <!-- ### 追加箇所 ### -->
    </bean>

[JVMのデフォルトロケールが、`LocaleResolver` のデフォルトロケールと一致しない場合]

`SimpleI18nCodeList` に `fallbackTo` プロパティを指定し、`LocaleResolver` のデフォルトロケールと同一のロケールを設定してください。

Bean定義については上記の「JVMインスタンスのデフォルトロケールが、デフォルトとして設定したい言語のロケールと一致しない場合」を参照してください。

`LocaleResolver` のデフォルトロケールについては、開発ガイドラインの\ `国際化 <http://terasolunaorg.github.io/guideline/5.5.1.RELEASE/ja/ArchitectureInDetail/WebApplicationDetail/Internationalization.html>`_\を参照してください。


[Step 4] `ReloadableCodeList` のイミュータブル対応に伴う `CodeListInterceptor` の仕様変更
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


[Step 5] TraceLoggingInterceptorでwarnHandlingNanosを設定する方法の修正
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

\ `TraceLoggingInterceptorでwarnHandlingNanosを設定する <http://terasolunaorg.github.io/guideline/5.5.1.RELEASE/ja/ArchitectureInDetail/GeneralFuncDetail/Logging.html#tracelogginginterceptor>`_\ 実装例が修正されました。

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


[Step 6] Spring Framework 5でのクエリ文字のエンコーディングの仕様変更に伴う `f:query()` と `f:u()` の変更
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Spring Framework 4までクエリ文字として使用できていた"\ ``+``\"の文字が、Spring Framework 5 よりエンコーディング対象外となりました。
クエリ文字列のエンコードを行う\ ``org.springframework.web.util.UriComponentsBuilder``\や\ ``org.springframework.web.util.UriUtils.encodeQueryParam``\メソッドは仕様変更され、"\ ``+``\"がエンコードされなくなりました。

共通ライブラリの\ ``f:query()``\、\ ``f:u()``\は上記の仕様変更されたクラスを内部で利用していますが、独自に"\ ``+``\"をエンコーディングすることで仕様変更の影響を受けないようにしています。

**[手順が必要なケース]**

\ ``f:query()``\や\ ``f:u()``\のエンコーディングに合わせるために、\ ``UriComponentsBuilder``\等を利用している場合は仕様変更の影響がないか確認を行ってください。

**[備考]**

\ ``UriComponentsBuilder``\ では、クエリパラメータに含まれる\ ``unreserved``\文字以外をエンコーディングする機能を提供しています。
この機能を用いる事でクエリパラメータに含まれる "\ ``+``\" のエンコーディングは可能です。


[Step 7] 共通ライブラリ使用時に不要な依存性が引き込まれてしまうバグ解消に伴う修正
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

5.4.1の共通ライブラリでは、バグにより不要な\ ``commons-logging``\への依存関係を持っていました。

このバグは、Spring IO PlatformからSpring FrameworkおよびSpring Securityを独自にバージョンアップしていたことが原因で発生していましたが、
5.5.1では、これらのライブラリはspring-boot-dependenciesに準拠するようになったため発生しなくなりました。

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

[Step 8] Apache POIバージョンアップに伴う対応
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

サポートするApache POIのバージョンが3.15から3.17にバージョンアップしました。

Apache POI 3.17では、削除予定であった複数の非推奨APIが削除されたため、これらを利用しているプロジェクトがコンパイルエラーとなります。

**[手順が必要なケース]**

Apache POIを利用し、かつ、3.17で削除されたAPIを利用している場合

**[修正方法]**

代替APIを利用するように修正してください。
修正方法は、Apache POI 3.16-beta2の `Deprecated List (POI API Documentation) <https://jar-download.com/javaDoc/org.apache.poi/poi/3.16-beta2/deprecated-list.html>`_ をご参照ください。


[Step 9] Guavaのバージョンアップに伴う対応
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

共通ライブラリが管理するGuavaのバージョンが20.0から27.0.1-jreになりました。

アプリケーションで利用しているライブラリがGuavaに依存しており、27.0.1-jreでは正常に動作しない場合、
pomファイルで\ ``guava.version``\プロパティを定義することで、任意のバージョンを指定して利用することが可能です。

例として、Selenium 3.0.1を利用する場合、一部のメソッドについてGuava 27.0.1-jreでは正常に動作せず、20.0で正常に動作することを確認しています。
これは、古いブラウザでE2Eテストを実施しており、Seleniumをspring-boot-dependenciesで管理する3.14.0にアップグレードできない場合の一例になります。

ただし、spring-boot-dependencies及び、共通ライブラリで管理されていないバージョンを利用する場合はアプリケーションの動作に影響がないことを、開発プロジェクトにて十分に動作検証を行ってください。

**[手順が必要なケース]**

* 利用しているライブラリがGuava 27.0.1-jreでは正常に動作しない場合。

**[修正方法]**

pomファイルに\ ``guava.version``\プロパティを追加し、使用するバージョンを指定してください。

* pom.xmlの定義例

.. code-block:: xml

    <properties>
        <!-- omitted -->
        <guava.version>20.0</guava.version> <!-- ### 追加箇所 ### -->
        <!-- omitted -->
    </properties>


[Step 10] `terasoluna-gfw-common` に新規コードリスト `SimpleReloadableI18nCodeList` を追加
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

コードリストの更新方法については、開発ガイドラインの\ `コードリストをリロードする場合 <http://terasolunaorg.github.io/guideline/5.5.1.RELEASE/ja/ArchitectureInDetail/WebApplicationDetail/Codelist.html#codelisttaskscheduler>`_\を参照してください。


[Step 11] `@ExistInCodeList` で `Number` 型をサポートするよう改善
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


[Step 12] 独自カスタマイズした `CodeList` の定義方法の修正
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

開発ガイドラインの\ `コードリストを独自カスタマイズする方法 <http://terasolunaorg.github.io/guideline/5.5.1.RELEASE/ja/ArchitectureInDetail/WebApplicationDetail/Codelist.html#originalcustomizecodelist>`_\ の実装例が修正されました。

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

.. code-block:: xml

    <bean id="CL_YEAR" class="com.example.sample.domain.codelist.DepYearCodeList">
        <property name="dateFactory" ref="dateFactory" />
    </bean>


[Step 13] `terasoluna-gfw-validator` に新規制約アノテーション `@ByteSize` を追加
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


[Step 14] HTMLファイルにインターセプターが適用されないことへの対応
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

ブランクプロジェクトの\ ``<mvc:interceptor>``\の定義から、\ ``.html``\で終わるパスを対象外とする設定が削除されました。

これはWebアプリ内の静的リソースであるHTMLファイルに対してインターセプターを適用しないための設定でしたが、静的リソースには機能していないことが判明したためです。

この変更により、リクエストパスに\ ``.html``\を付与した場合も正常にインターセプターが適用されるようになりました。

**[手順が必要なケース]**

この手順の適用は必須です。

**[修正方法]**

\ ``spring-mvc.xml``\に定義されている全ての\ ``<mvc:interceptor>``\から、\ ``<mvc:exclude-mapping path="/**/*.html" />``\を削除してください。

* \ ``spring-mvc.xml``\の定義例

.. code-block:: xml

    <mvc:interceptors>

        <!-- omitted -->

        <mvc:interceptor>
            <mvc:mapping path="/**" />
            <mvc:exclude-mapping path="/resources/**" />
            <mvc:exclude-mapping path="/**/*.html" /> <!-- ### 削除箇所 ### -->
            <!-- omitted -->
        </mvc:interceptor>

        <!-- omitted -->

    </mvc:interceptors>


[Step 15] 推奨するPasswordEncoder（アルゴリズム）の変更
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

TERASOLUNA Server Framework for Javaでは5.5.1から、OWASP(Open Web Application Security Project)で推奨されるPBKDF2アルゴリズムの使用を推奨しています。

ブランクプロジェクトの5.5.1からは、\ ``PasswordEncoder``\をPBKDF2アルゴリズムを使用する形に変更しました。

現在利用している\ ``PasswordEncoder``\から、\ ``Pbkdf2PasswordEncoder``\に移行することを推奨します。

**[手順が必要なケース]**

この手順の適用は任意です。必要に応じて、次の修正を行ってください。

**[修正方法]**

ブランクプロジェクトの\ ``applicationContext.xml``\に定義されている\ ``BCryptPasswordEncoder``\を\ ``Pbkdf2PasswordEncoder``\に移行する場合、以下のように書き換えてください。

【修正前】

.. code-block:: xml

    <bean id="passwordEncoder" class="org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder" /> 

【修正後】

.. code-block:: xml

    <bean id="passwordEncoder" class="org.springframework.security.crypto.password.Pbkdf2PasswordEncoder" />

既存の\ ``PasswordEncoder``\でハッシュ化したパスワードは、変更後の\ ``Pbkdf2PasswordEncoder``\では照合することができません。また、ハッシュ化は暗号化と異なりハッシュ化されたパスワードを複合することもできません。

セキュリティ向上のためパスワードのハッシュ化に\ ``Pbkdf2PasswordEncoder``\を利用したいが、既存の\ ``PasswordEncoder``\でハッシュ化したパスワードも利用し続ける必要がある場合は、次節で説明を行う\ ``DelegatingPasswordEncoder``\の適用を検討してください。

**[備考]**

デフォルト設定の\ ``Pbkdf2PasswordEncoder``\は\ ``BCryptPasswordEncoder``\に比べ、イテレーション回数が多くパフォーマンスが低下します。

詳細は\ `Pbkdf2PasswordEncoderのカスタマイズ <http://terasolunaorg.github.io/guideline/5.5.1.RELEASE/ja/Security/Authentication.html#pbkdf2passwordencoder>`_\を参照してください。


[Step 16] パスワードの照合に複数のPasswordEncoderを利用するための変更
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Spring Security 5.0 より\ ``org.springframework.security.crypto.password.DelegatingPasswordEncoder``\が追加されました。
\ ``DelegatingPasswordEncoder``\はハッシュ値の照合の際に、対応する\ ``PasswordEncoder``\に処理を委譲します。
ハッシュ値の照合に複数の\ ``PasswordEncoder``\を使用できるようになるため、別々の\ ``PasswordEncoder``\でハッシュ化されたパスワードを管理することが容易になります。

\ ``PasswordEncoder``\の移行を行う際には、移行前後の\ ``PasswordEncoder``\での照合に対応するためのアプリケーションの実装や、移行後の\ ``PasswordEncoder``\でハッシュ化しなおすための既存パスワードの初期化が不要となるため、
\ ``DelegatingPasswordEncoder``\を利用することを推奨します。

**[手順が必要なケース]**

この手順の適用は任意ですが、次のケースに当てはまる場合は、修正を行うことを推奨します。

* 前述の「[Step 15] 推奨するPasswordEncoder（アルゴリズム）の変更」により\ ``Pbkdf2PasswordEncoder``\への移行を行う場合。
* 後述の「[Step 17] 非推奨アルゴリズムのPasswordEncoderが廃止されたことに伴う修正」により\ ``MessageDigestPasswordEncoder``\への移行を行う場合。

また、上記ケースに当てはまらない場合についても将来的に使用する\ ``PasswordEncoder``\（アルゴリズム）の変更を考慮して、直近で\ ``PasswordEncoder``\の移行を行わない場合でも\ ``DelegatingPasswordEncoder``\を利用することを推奨します。

**[修正方法]**

ブランクプロジェクトの\ ``applicationContext.xml``\に定義されている\ ``BCryptPasswordEncoder``\を\ ``Pbkdf2PasswordEncoder``\に移行する際に、\ ``DelegatingPasswordEncoder``\を利用する場合は以下のように書き換えてください。

【修正前】

.. code-block:: xml

    <bean id="passwordEncoder" class="org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder" /> 

【修正後】

.. code-block:: xml

    <bean id="passwordEncoder" class="org.springframework.security.crypto.password.DelegatingPasswordEncoder">
        <constructor-arg name="idForEncode" value="pbkdf2" />
        <constructor-arg name="idToPasswordEncoder">
            <map>
                <entry key="pbkdf2">
                    <bean class="org.springframework.security.crypto.password.Pbkdf2PasswordEncoder" />
                </entry>
            </map>
        </constructor-arg>
        <property name="defaultPasswordEncoderForMatches">
            <bean class="org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder" />
        </property>
    </bean>

\ ``DelegatingPasswordEncoder``\を利用すると、ハッシュ化に利用した\ ``PasswordEncoder``\の識別子が付与されるためハッシュ値が長くなります。
また、\ ``PasswordEncoder``\の変更によってもハッシュ値が移行前より長くなる場合があるため、データベースでは適宜カラムサイズを変更する必要があります。

詳細については、開発ガイドラインの\ `DelegatingPasswordEncoder <http://terasolunaorg.github.io/guideline/5.5.1.RELEASE/ja/Security/Authentication.html#delegatingpasswordencoder>`_\を参照してください。


[Step 17] 非推奨アルゴリズムのPasswordEncoderが廃止されたことに伴う修正
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Spring Security 5.0 から\ ``org.springframework.security.authentication.encoding.PasswordEncoder``\が廃止されました。
廃止された\ ``PasswordEncoder``\は固定のソルトを使用しますが、Spring Security 5 では固定のソルトを使用する\ ``PasswordEncoder``\は提供されなくなりました。
固定のソルトを使用し続けることはセキュリティ上のリスクが伴うことから、ランダムなソルトを使用する\ ``org.springframework.security.crypto.password.PasswordEncoder``\に移行することを推奨します。

使用するハッシュ化アルゴリズムに制約が存在しない場合は前々節で紹介した\ ``Pbkdf2PasswordEncoder``\に移行することを推奨します。
ハッシュ化アルゴリズムの制約が存在し、\ ``SHA-1``\や\ ``SHA-256``\、\ ``MD5``\等を使用しなくてはいけない場合は\ ``MessageDigestPasswordEncoder``\を使用してください。

**[手順が必要なケース]**

Spring Security 5.0 で廃止になった非推奨アルゴリズムの\ ``org.springframework.security.authentication.encoding.PasswordEncoder``\（\ ``ShaPasswordEncoder``\等）を利用している場合。

**[修正方法]**

廃止になった非推奨アルゴリズムの\ ``PasswordEncoder``\の代替として、\ ``MessageDigestPasswordEncoder``\（\ ``org.springframework.security.crypto.password.PasswordEncoder``\の実装クラス）を使用します。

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

詳細については、開発ガイドラインの\ `MessageDigestPasswordEncoderの利用 <http://terasolunaorg.github.io/guideline/5.5.1.RELEASE/ja/Security/Authentication.html#messagedigestpasswordencoder>`_\を参照してください。


[Step 18] JMSに関連するBean定義の記載ファイル変更に伴う修正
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


[Step 19] JDBCドライバーのバージョンの変更
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

ブランクプロジェクトのpomファイルで、 `PostgreSQL JDBC Driver` と `Oracle JDBC` のバージョン定義を更新しました。

これらのJDBCドライバーは上位互換性が保障されているため、最新バージョンを使用することを推奨します。

**[手順が必要なケース]**

この手順の適用は任意ですが、次のケースに当てはまる場合は、修正を行うことを推奨します。

* PostgreSQL 8.2以降のバージョンを使用している。
* Oracle Database 11.1以降のバージョンを使用している。

**[修正方法]**

【PostgreSQLを使用する場合】

pomファイルのプロパティを修正してください。

* pom.xml

.. code-block:: xml

    <properties>
        <!-- omitted -->
        <postgresql.version>42.2.5</postgresql.version> <!-- ### 修正箇所 ### -->
        <!-- omitted -->
    </properties>


【Oracle Databaseを使用する場合】

pomファイルの\ ``ojdbc``\のdependency定義とプロパティを修正してください。
設定はOracle Maven Repositoryに準拠しています。

* pom.xml

.. code-block:: xml

    <dependencyManagement>
        <dependencies>
        <!-- omitted -->
            <dependency>
                <groupId>com.oracle.jdbc</groupId>
                <artifactId>ojdbc8</artifactId>>  <!-- ### 修正箇所 ### -->
                <version>${ojdbc.version}</version>
            </dependency>
        <!- omitted -->
        </dependencies>
    </dependencyManagement>

    <properties>
        <!-- omitted -->
        <ojdbc.version>18.3</ojdbc.version> <!-- ### 修正箇所 ### -->
        <!-- omitted -->
    </properties>


[Step 20] Maven CentralのSNAPSHOTリポジトリの定義の削除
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


[Step 21] iTextのサポート終了に伴う対応
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Spring Framework 5.0.2以前ではiText 2.1.7をサポートしていましたが、後継のiText 5.0.0よりAGPLライセンスに変更されたため、
Spring Framework 5.0.3以降ではiTextからフォークされた\ `OpenPDF <https://github.com/LibrePDF/OpenPDF>`_\ （LGPL 3.0とMPL 2.0のデュアルライセンス）をサポートしています。

TERASOLUNA Server Framework for Javaも上記変更に準拠し、5.5.1以降ではOpenPDFをサポートしています。

OpenPDFでは、iText 2.1.7からいくつかのバグや脆弱性が修正されています。

なお、5.4.1以前のitext 2.1.7から依存ライブラリの除外を行っていた設定につきましては、本来不要な設定であったため、今回併せて修正しています。

**[手順が必要なケース]**

iTextを利用している場合。

**[修正方法]**

以下のようにpomファイルの依存関係を変更してください。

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
            <groupId>com.github.librepdf</groupId>
            <artifactId>openpdf</artifactId>
        </dependency>
    </dependencies>

なお、iText 2.1.7を利用する場合、日本語の出力を行うためにはiTextAsianを依存ライブラリに追加する必要がありましたが、
OpenPDFはデフォルトで日本語に対応しているため、追加している場合、pomファイルから依存関係の削除が必要になります。

iTextAsianはMaven Central Repositoryで公開されないライブラリであり、各開発プロジェクトで参照するための対応を行っていると思われます。
これらの設定も不要となるため、併せて見直してください。

以下は利用方法の一例になります。

* maven-install-pluginを利用してアプリケーションのビルド時にローカルリポジトリにインストールしている場合、その設定が不要となります。
* Nexus等のリポジトリやファイルサーバーで公開している場合、公開は不要となります。


[Step 22] Spring Framework 5よりJasperReportsがサポート対象外となったことに伴う対応
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Spring Framework 5よりJasperReportsがサポート対象外となりました。

以下のパッケージのクラス（Spring FrameworkとJasperReportsの連携クラス）が削除されたため、これらを利用しているプロジェクトがコンパイルエラーとなります。

* `org.springframework.ui.jasperreports`
* `org.springframework.web.servlet.view.jasperreports`

JasperReportsを継続して使用するためには、上記に相当するクラスを独自に実装する必要があります。

**[手順が必要なケース]**

\ ``JasperReportsCsvView``\等のSpring FrameworkとJasperReportsとの連携クラスを使用している場合。

**[修正方法]**

JasperReportsを継続して使用するためには、上記に相当するクラスを独自に実装する必要があります。

なお推奨はいたしませんが、\ `Spring Framework 4.3.14.RELEASE <https://github.com/spring-projects/spring-framework/tree/v4.3.14.RELEASE>`_\で提供される
上記のパッケージのソースコードをコピーしてプロジェクト上に配置することで、今まで通りJasperReportsを利用できることを確認しています。
（検証ではCSVファイルのダウンロードができることを確認しています。）

移行に際しては、プロジェクトチームの責任の下、十分な回帰試験を実施するようお願いいたします。
また、Spring Frameworkのソースコードを流用される場合は、ソフトウェアライセンスに基づき適切な対応を行ってください。

**[備考]**

Spring Framework 5より、同様にVelocityもサポート対象外となりました。


[Step 23] Spring Data 2.0 でのCrudRepositoryのメソッドシグネチャ変更に伴う修正
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Spring Data 2.0から\ ``CrudRepository``\のメソッドシグネチャが変更されました。
この変更では、Java 8で導入された `Optional` への対応と、メソッド命名規則の変更が行われました。

開発ガイドラインでは、メソッド名はSpring Data 1.0の命名規則に準拠したものを記載し、JPAに関わる実装のみSpring Data 2.0に対応しています。

**[手順が必要なケース]**

以下のケースと全て一致する場合は、次の変更を行ってください。

* データべースアクセスにJPAを利用している。
* \ ``CrudRepository``\を利用している。

\ ``CrudRepository``\を継承するクラスを利用する場合についても修正が必要になります。
一覧については開発ガイドラインの\ `Spring Data提供のインタフェースを継承する <http://terasolunaorg.github.io/guideline/5.5.1.RELEASE/ja/ArchitectureInDetail/DataAccessDetail/DataAccessJpa.html#spring-data>`_\を参照してください。

また、\ ``@NoRepositoryBean``\か\ ``@RepositoryDefinition``\を付与したRepositoryインタフェースでは、\ ``CrudRepository``\の任意のメソッドを暗黙的に実装することができます。
これらのクラスを利用している場合は影響の有無を確認し、必要に応じて修正を行ってください。

**[修正方法]**

対象のRepositoryインタフェースのメソッドを以下の表に従い修正してください。
対象のRepositoryを利用するService等も同様に修正する必要があります。

.. tabularcolumns:: |p{0.30\linewidth}|p{0.30\linewidth}
.. list-table::
    :header-rows: 1
    :widths: 50 50

    * - 変更前メソッド
      - 変更後
    * - void delete(ID id)
      - void deleteById(ID id)
    * - void delete(Iterable<? extends T> entities)
      - void deleteAll(Iterable<? extends T> entities)
    * - boolean exists(ID id)
      - boolean existsById(ID id)
    * - Iterable<T> findAll(Iterable<ID> ids)
      - Iterable<T>	 findAllById(Iterable<ID> ids)
    * - T findOne(ID id)
      - Optional<T> findById(ID id)
    * - <S extends T> Iterable<S> save(Iterable<S> entities)
      - <S extends T> Iterable<S> saveAll(Iterable<S> entities)


なお、findByIdメソッドは戻り値型が\ ``Optional``\となるため、Service等のロジックで\ ``Optional``\を適切にハンドリングする必要があります。
\ `Optional <https://docs.oracle.com/javase/jp/8/docs/api/java/util/Optional.html>`_\のJavadoc等を参考に対応してください。


[Step 24] 非推奨アルゴリズムのAbstractExcelViewが廃止されたことに伴う修正
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Spring Framework 4.2から非推奨となっていた\ ``org.springframework.web.servlet.view.document.AbstractExcelView``\が、Spring Framework 5.0で廃止となりました。
\ ``AbstractExcelView``\を利用している場合、コンパイルエラーとなります。

**[手順が必要なケース]**

\ ``AbstractExcelView``\を利用している場合、この手順の適用は必須です。

**[修正方法]**

\ ``AbstractExcelView``\の代わりに \ ``org.springframework.web.servlet.view.document.AbstractXlsView``\等を利用するように変更してください。

\ ``AbstractXlsView``\は\ ``AbstractExcelView``\と同じくXLS形式のExcelファイルに対応するクラスになります。
使用するExcelファイルをXLSX形式に変更できる場合は、\ ``AbstractXlsxView``\に移行することを推奨します。

[Step 25] Spring Framework 5よりSpELにnull-safetyの機能が追加されたことに伴う対応
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Spring Framework 5より、SpringのコアAPIに\ `null-safety <https://docs.spring.io/spring/docs/5.1.4.RELEASE/spring-framework-reference/core.html#null-safety>`_\ の機能が取り入れられ、
SpELが解釈される際の\ ``null``\に対する動作も変更(\ `SPR-15540 <https://jira.spring.io/browse/SPR-15540>`_\ )されました。

これにより、SpELが解釈した値が\ ``null``\ となった場合、従来とは異なる動きをする場合があります。

例えば、\ ``Map``\ から値を取得するSpELでキー値に\ ``null``\ となる値を入力すると、
Spring Framework 4以前ではそのまま\ ``Map``\ に\ ``null``\ が渡され該当する値がないため\ ``null``\ が返却されていましたが、
Spring Framework 5以降ではキーとなるSpELを評価した結果に対する\ ``null``\ チェックが追加されており、\ ``null``\ の場合は\ ``IllegalStateException``\ が発生するようになりました。

**[手順が必要なケース]**

SpELを利用し、かつ、\ ``null``\ を考慮した実装を行っていない場合

**[修正方法]**

\ ``Map``\ を利用するSpELではキーとする値に対して事前に\ ``null``\ チェックを行うなど、\ ``null``\ を考慮した実装になるように修正を行ってください。

例えば以下のような実装を行っていた場合、\ ``departmentCode``\ が\ ``null``\ でないことをチェックするように修正してください。

【修正前】

.. code-block:: java

    @PreAuthorize("#employee.department[#account.departmentCode] == '人事部'")
    public User getUserInformation(Employee employee, Account account) {
        // omitted
    }

【修正後】

.. code-block:: java

    @PreAuthorize("#account.departmentCode != null && #employee.department[#account.departmentCode] == '人事部'")
    public User getUserInformation(Employee employee, Account account) {
        // omitted
    }


[Step 26] Spring Framework 5.0.0より、Spring JMSの動作にJMS 2.0のAPIが必要になったことに伴う対応
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Spring Framework 5.0より、JMS 2.0がサポートされました。
JMS 1.1との後方互換性も維持されているため、JMS 1.1で動作させることも可能ですが、JMS 1.1で動作させる場合でも、JMS 2.0のAPIをクラスパスに追加する必要があります。

詳細は、\ `spring-projects/spring-framework/issues/#18366 <https://github.com/spring-projects/spring-framework/issues/18366>`_\ を参照してください。

**[手順が必要なケース]**

以下の全てに当てはまる場合は対応が必要です。

* JMS 1.1を利用している場合
* アプリケーションサーバがJMS 2.0に対応しておらず、JMS API 2.0のライブラリを持たない場合

**[修正方法]**

JMS 2.0のAPIを依存関係に追加します。

* pom.xml

.. code-block:: xml

    <dependencies>
        <!-- ### 追加箇所 開始 ### -->
        <dependency>
            <groupId>javax.jms</groupId>
            <artifactId>javax.jms-api</artifactId>
            <scope>runtime</scope>
        </dependency>
        <!-- ### 追加箇所 終了 ### -->

        <!-- omitted -->

    </dependencies>


[Step 27] アップロードファイルのサイズ超過時に発生する例外が詳細化されたことに伴う修正
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Spring 5.0より、アップロードされたファイルやマルチパートのリクエストが指定サイズを超過した場合に、\ ``MultipartException``\のサブクラスの\ ``MaxUploadSizeExceededException``\をスローするように改善されました。

ただし、本改善ではAPサーバがスローしたサイズ超過等の例外のメッセージに応じて\ ``MultipartException``\とするか\ ``MaxUploadSizeExceededException``\を決定しており、APサーバの実装によっては超過であっても
従来通り\ ``MultipartException``\をスローします。
Tomcat 9.0.10およびWebLogic 12.2.1.3において、\ ``MaxUploadSizeExceededException``\となることを確認しています。

\ ``MultipartException``\については、開発ガイドラインの\ `ファイルアップロードの例外ハンドリング設定 <http://terasolunaorg.github.io/guideline/5.5.1.RELEASE/ja/ArchitectureInDetail/WebApplicationDetail/FileUpload.html#id5>`_\を参照してください。

**[手順が必要なケース]**

この手順の適用は任意です。以下のすべてと一致する場合は、次の実装を行ってください。

* 使用するAPサーバで、アップロードされたファイルやマルチパートのリクエストが指定サイズを超過した例外が\ ``MaxUploadSizeExceededException``\に解釈される。
* 業務仕様上、アップロードされたファイルやマルチパートのリクエストのサイズ超過とその他の例外を区別する必要がある。

なお、利用するAPサーバで\ ``MaxUploadSizeExceededException``\に解釈されるかどうかは、動作検証していただくか各ベンダーにお問い合わせください。

**[備考]**

サイズ超過とその他の例外を区別する必要がない場合でも、発生する例外が\ ``MultipartException``\から\ ``MaxUploadSizeExceededException``\になることによる影響がないか確認をおこなってください。

**[実装方法]**

\ ``MultipartException``\の例外ハンドリングを行っている箇所で、同様に\ ``MaxUploadSizeExceededException``\をハンドリングするよう変更してください。

* \ ``MiltipartFilter``\使用時の実装例

\ ``error-page``\要素は上から順に評価されるため、\ ``MaxUploadSizeExceededException``\は\ ``MultipartException``\の前に追加してください。

.. code-block:: xml

    <!-- ### 追加箇所 開始 ### -->
    <error-page>
        <exception-type>org.springframework.web.multipart.MaxUploadSizeExceededException</exception-type>
        <location>/WEB-INF/views/common/error/fileUploadSizeOverError.jsp</location>
    </error-page>
    <!-- ### 追加箇所 終了 ### -->

    <error-page>
        <exception-type>org.springframework.web.multipart.MultipartException</exception-type>
        <location>/WEB-INF/views/common/error/fileUploadError.jsp</location>
    </error-page>


* \ ``MiltipartFilter``\を使用しない場合の実装例

\ ``SimpleMappingExceptionResolver``\の\ ``exceptionMappings``\プロパティに指定した例外は上から順に評価されるため、\ ``MaxUploadSizeExceededException``\は\ ``MultipartException``\の前に追加してください。

.. code-block:: xml

    <bean class="org.terasoluna.gfw.web.exception.SystemExceptionResolver">
        <!-- omitted -->
        <property name="exceptionMappings">
            <map>
                <!-- omitted -->
                <entry key="MaxUploadSizeExceededException"
                       value="common/error/fileUploadSizeOverError" />  <!-- ### 追加箇所 ### -->
                <entry key="MultipartException"
                       value="common/error/fileUploadError" />
            </map>
        </property>
        <property name="statusCodes">
            <map>
                <!-- omitted -->
                <entry key="common/error/fileUploadSizeOverError" value="400" />  <!-- ### 追加箇所 ### -->
                <entry key="common/error/fileUploadError" value="400" />
            </map>
        </property>
        <!-- omitted -->
    </bean>


[Step 28] ページネーションの検索結果をSQLでソートする方法の追加に伴う修正
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

開発ガイドラインのMybatis3を使用したEntityの検索処理に、ページネーション検索の結果をソートする
\ `実装例 <http://terasolunaorg.github.io/guideline/5.5.1.RELEASE/ja/ArchitectureInDetail/DataAccessDetail/DataAccessMyBatis3.html#dataaccessmybatis3howtousefindpageusingsort>`_\が追加されました。

この実装例では `Pageable` オブジェクトの `sort` プロパティを利用して、SQLで検索結果のソートを行います。

**[手順が必要なケース]**

この手順の適用は任意ですが、以下のケースに当てはまる場合は、次の修正を行うことを推奨します。

* Mybatis3を使用したページネーション検索で、SQLでのソートを独自に実装している。

**[修正方法]**

開発ガイドラインの\ `実装例 <http://terasolunaorg.github.io/guideline/5.5.1.RELEASE/ja/ArchitectureInDetail/DataAccessDetail/DataAccessMyBatis3.html#dataaccessmybatis3howtousefindpageusingsort>`_\を確認し、実装を修正してください。

MyBatis3で `Pageable` オブジェクトを利用した検索結果のソートを行う場合、ソート条件は置換変数を使用して埋め込む必要があるため、SQL Injectionが発生する可能性があります。
独自の実装を行っている場合は特に、SQL Injectionを考慮し適切に対策が行われているかの確認を行ってください。

詳細は\ `SQL Injection対策 <http://terasolunaorg.github.io/guideline/5.5.1.RELEASE/ja/ArchitectureInDetail/DataAccessDetail/DataAccessMyBatis3.html#dataaccessmybatis3howtousesqlinjectioncountermeasure>`_\を参照してください。


[Step 29] Spring SecurityのBase64クラスが非推奨になったことに伴う修正
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Spring Security 5 から\ ``org.springframework.security.crypto.codec.Base64``\が非推奨となりました。
そのため、Java 8 から導入された\ ``java.util.Base64``\ を使用することを推奨します。

**[手順が必要なケース]**

\ ``org.springframework.security.crypto.codec.Base64``\を使用している。

**[修正方法]**

以下の例を参考にimport文、メソッドを修正してください。

【修正前】

.. code-block:: java

    import org.springframework.security.crypto.codec.Base64;

    // ommited

    public byte[] encode(byte[] src){

        return new Base64.encode(src);

    }

    public String encodeToString(byte[] src){

        return new String(Base64.encode(src));

    }

    public byte[] decode(byte[] src){

        return new Base64.decode(src);

    }

【修正後】

.. code-block:: java

    import java.util.Base64;

    // ommited

    public byte[] encode(byte[] src){

        return Base64.getEncoder().encode(src);

    }

    public String encodeToString(byte[] src){

        return Base64.getEncoder().encodeToString(src);

    }

    public byte[] decode(byte[] src){

        return Base64.getDecoder().decode(src);

    }


[Step 30] リダイレクトURIのホワイトリストチェックの仕様が変更されたことへの対応
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Spring Security OAuth 2.2.2 より、リダイレクトURIのホワイトリストチェックの仕様が変更されました。

クライアントが認可リクエスト時に申告するリダイレクトURIについて、2.2.1以前では認可サーバに登録されたリダイレクトURIのパス配下であることを確認していましたが、2.2.2ではパスと完全一致することを確認するようになりました。
そのため、認可サーバにはリダイレクトするすべてのパスを登録する必要があります。

**[手順が必要なケース]**

リダイレクトURIのホワイトリストに登録されているパスがリダイレクトするパスと完全一致していない場合。

**[修正方法]**

リダイレクトURIのホワイトリストに、リダイレクトするすべてのパスを登録するように修正してください。

開発ガイドラインの `クライアントの認証 <http://terasolunaorg.github.io/guideline/5.4.1.RELEASE/ja/Security/OAuth.html#oauthauthorizationserverclientauthentication>`_ に準拠した実装の場合は、認証パラメータを管理するDBのテーブルにリダイレクトURIのレコードを追加してください。


[Step 31] セキュリティヘッダが書き込まれるタイミングが変更されたことに伴う対応
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Spring Securityのセキュリティヘッダを書き込む\ ``HeaderWriterFilter``\において、
Spring Security 4.2.4では、フィルタ実行時（リクエスト受付時）にセキュリティヘッダの書き込みを行っていましたが、
Spring Security 5.0.2以降ではレスポンスのコミットまたはインクルード時にセキュリティヘッダの書き込みを行うよう変更されました。
これにより、Controller等の処理より後にセキュリティヘッダが書き込まれるようになりました。

この変更により、「Spring Securityによって必ずCache-Controlヘッダが書き込まれることにより、Controller等で書き込んだ同ヘッダが有効にならない事象」が解決されました。

ただし、この変更は不完全であり、Cache-Controlヘッダとそれ以外のセキュリティヘッダにより動作が異なります。

* Cache-Controlヘッダ

  | レスポンスのコミットまたはインクルード時にCache-Controlヘッダがない場合、Spring SecurityによってCache-Controlヘッダが書き込まれます。
  | Controller等で同ヘッダが書き込まれた場合は、Spring Securityによる書き込みは行われません。

* Cache-Controlヘッダ以外

  | レスポンスのコミットまたはインクルード時にSpring Securityによって必ず該当のセキュリティヘッダが書き込まれます。
  | Controller等で同ヘッダが書き込まれた場合は、従来と同様に重複するがその順序が異なります。
 
詳細は、開発ガイドラインの \ `セキュリティヘッダの選択 <http://terasolunaorg.github.io/guideline/5.5.1.RELEASE/ja/Security/LinkageWithBrowser.html#id7>`_\ の
Warning「個別に付与したセキュリティヘッダがSpring Securityにより上書き（追加）される問題」をご参照ください。

また、**この変更はDelegatingRequestMatcherHeaderWriterの動作に大きく影響します。**

具体的には、\ ``DelegatingRequestMatcherHeaderWriter``\が委譲する\ ``RequestMatcher``\によるリクエストパスの判定は、セキュリティヘッダの書き込み時に行われます。
このタイミングが変更されたことにより、リクエストがフォワードされた場合、リクエストパスが変更され意図した通りにリクエストパスの判定が行われなくなりました。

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
  開発ガイドラインの \ `HTTPレスポンスのキャッシュ制御有無 <http://terasolunaorg.github.io/guideline/5.5.1.RELEASE/ja/ArchitectureInDetail/WebApplicationDetail/ExceptionHandling.html#http>`_\ をご参照ください。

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
このタイミングが変更されたことにより、リクエストがフォワードされた場合、リクエストパスが変更され意図した通りにリクエストパスの判定が行われなくなりました。

特にTilesを使用するアプリケーションでは、Tilesによりリクエストがフォワードされるため、\ ``DelegatingRequestMatcherHeaderWriter``\が正常に動作しなくなる場合があります。  
詳細は、開発ガイドラインの \ `リクエストパターン毎のセキュリティヘッダの出力 <http://terasolunaorg.github.io/guideline/5.5.1.RELEASE/ja/Security/LinkageWithBrowser.html#id12>`_\ の
Warning「指定したパスが意図した通りに認識されない問題」をご参照ください。

**[手順が必要なケース]**

\ ``DelegatingRequestMatcherHeaderWriter``\を利用してリクエストのパターン毎にセキュリティヘッダの出力を制御しており、以下のいずれかに当てはまる場合は対応が必要です。

* Controllerでリクエストのフォワード（返却値にforward:を付与）を行っている
* JSPでリクエストのフォワード（jsp:forwardタグ等を利用）を行っている
* Tilesを使用し、Tilesによりリクエストがフォワードされている
* 上記以外に任意のフォワードを行っている

上記のうち、Tilesは扱うJSPの容量により、フォワードされる場合とされない場合があることを確認しています。

**[修正方法]**

以下のいずれかの修正を行います。

* \ ``HeaderWriterFilter``\と\ ``DelegatingRequestMatcherHeaderWriter``\を独自に実装し、フィルタ実行時にリクエストパスを判定する。
* \ ``DelegatingRequestMatcherHeaderWriter``\が委譲する\ ``RequestMatcher``\を拡張し、フォワード元のリクエストパスを判定する。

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


[Step 32] Hibernate 5.2.12より関連Entityのロードタイミングが改善されたことへの対応
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Hibernate 5.2.12より関連EntityのLazy Loadにおけるロードタイミングが改善されました。
この変更により、キー項目（\ ``@Id``\項目）にアクセスしたときは関連Entityがロードされず、キー項目以外にアクセスしたときのみロードされるようになりました。

キー項目にアクセスすることで関連Entityのロードを行っている場合に、この変更の影響を受ける可能性があります。
キー項目にアクセスしてもロードが行われないため、意図しないポイントで関連Entityのロードが行われることになります。
EntityManagerの生存期間外で関連Entityのロードが行われた場合、\ ``org.hibernate.LazyInitializationException``\が発生しますので、ご注意ください。

**[手順が必要なケース]**

以下の条件をすべて満たす場合

* データベースアクセスにJPAを利用している
* 関連EntityのLazy Loadを利用している
* キー項目（\ ``@Id``\項目）にアクセスすることで関連Entityのロードを行っている

なお、関連エンティティのLazy Loadを利用しているかどうかの判断は開発ガイドラインの `IDを指定してEntityを1件取得 <http://terasolunaorg.github.io/guideline/5.5.1.RELEASE/ja/ArchitectureInDetail/DataAccessDetail/DataAccessJpa.html#identity1>`_ のNote「関連Entityのロードタイミングについて」をご参照ください。

また、キー項目（\ ``@Id``\項目）にアクセスすることで関連Entityのロードを行っている実装例を以下に記載します。

以下の例では、Serviceクラスから主Entity（\ ``Reserve``\）を通して、関連Entity（\ ``Customer``\）の\ ``customerCode``\にアクセスしています。

主Entity

.. code-block:: java

    @Entity
    @Table(name = "reserve")
    public class Reserve implements Serializable {
        
        // omitted getter and setter
        @JoinColumn(name = "customer_code", referencedColumnName = "customer_code")
        @ManyToOne(optional = false, fetch = FetchType.LAZY)
        private Customer customer;
    }

関連Entity

.. code-block:: java

    @Entity
    @Table(name = "customer")
    public class Customer implements Serializable {
        
        // omitted getter and setter
        @Id
        @Column(name = "customer_code")
        private String customerCode;
        
        @Column(name = "customer_name")
        private String customerName;
    }

Service

.. code-block:: java

    // キー項目にアクセスしている例
    reserve.getCustomer().getCustomerCode();


**[修正方法]**

関連Entityのロードを行っている箇所では、キー項目以外にアクセスするように修正します。
例えば上記例では、\ ``customerCode``\ではなく\ ``customerName``\にアクセスするよう修正します。

**[備考]**

なお、併せてLazy Loadを行う関連Entityの引き継ぎについて、
開発ガイドラインの `OpenEntityManagerInViewInterceptorの設定 <http://terasolunaorg.github.io/guideline/5.5.1.RELEASE/ja/ArchitectureInDetail/DataAccessDetail/DataAccessJpa.html#openentitymanagerinviewinterceptor>`_ にて
新たにWarning「意図せぬLazyInitializationExceptionの発生を防止するために」が追加されました。

\ `Lazy Loadを行う関連Entityの引き継ぎの注意点追加に伴う対応 <https://github.com/terasolunaorg/terasoluna-gfw/wiki/Migration-Guide-5.4.2_ja.html#step-x-lazy-loadentity>`_\を参照して必要な対応を行ってください。


[Step 33] PostgreSQLを使用する際にnowait句が付加されない不具合がHibernate 5.2.1より解消されたことに伴う対応
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Hibernate 5.0では、PostgreSQLで\ ``nowait``\を使用するよう設定しても、発行するSQLに\ ``nowait``\句が付加されない場合がありました(`HHH-10797 <https://hibernate.atlassian.net/browse/HHH-10797>`_)。

この不具合がHibernate 5.2.1で修正され発生しなくなりました。

**[手順が必要なケース]**

Hibernate 5.2.0以前とPostgreSQLを合わせて使用し、 `nowait` 句が付加されない不具合の対応を行っていた場合、必要に応じて修正を行ってください。

**[修正内容]**

\ `不具合の対応 <https://github.com/terasolunaorg/terasoluna-gfw/wiki/Migration-Guide-5.3.0_ja#step-13-jpahibernate-orm%E3%81%8B%E3%82%89postgresql%E3%82%92%E4%BD%BF%E7%94%A8%E3%81%99%E3%82%8B%E9%9A%9B%E3%81%ABnowait%E5%8F%A5%E3%81%8C%E4%BB%98%E5%8A%A0%E3%81%95%E3%82%8C%E3%81%AA%E3%81%84%E4%B8%8D%E5%85%B7%E5%90%88%E3%81%AE%E5%AF%BE%E5%BF%9C>`_\を削除してください。


[Step 34] Hibernate 5.2.11において、不完全なQuery(JPQL)が実行されてしまうバグが修正されたことへの対応
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Hibernate 5.2.11において、不完全なQuery(JPQL)が実行されてしまうバグが修正されました。

Hibernate 5.2.10以前においては、Query(JPQL)に余分な閉じ括弧があった場合、それ以降が無視された不完全なQuery(JPQL)が実行されてしまうバグが存在しましたが、
Hibernate 5.2.11で修正され、Query(JPQL)解釈時に例外がスローされるように改善されました。

開発ガイドラインで紹介している方法では、

* Queryメソッドで\ ``@Query``\アノテーションのvalue属性に指定したJPQL
* カスタムメソッドで\ ``EntityManager#createQuery``\に指定したJPQL

で発生することを確認しています。

詳細は、HibernateのJIRA( `HHH-11942 <https://hibernate.atlassian.net/browse/HHH-11942>`_ )をご参照ください。

**[手順が必要なケース]**

余分な閉じ括弧を含む不正なQuery(JPQL)を記載していた場合。

上記に当てはまる場合、バージョンアップに伴ってQuery(JPQL)解釈時に\ ``IllegalArgumentException``\が発生します。

**[修正方法]**

Query(JPQL)から余分な閉じ括弧を削除してください。

併せて、移行前のバージョンでは不完全なQuery(JPQL)が実行されてしまっていたため、アプリケーションの挙動に問題がなかったか、影響調査を実施してください。


[Step 35] 一部のHibernate Validatorの独自アノテーションがBean Validation 2.0より標準で提供されるようになったことへの対応
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

従来、Hibernate Validatorの独自アノテーションであった\ ``@Email``\、\ ``@NotBlank``\、\ ``@NotEmpty``\は、Bean Validation 2.0より標準で提供されるようになりました。
これに伴い、Hibernate Validator 6.0より、Hibernate Validatorが提供する\ ``@Email``\、\ ``@NotBlank``\、\ ``@NotEmpty``\は非推奨となりました。
引き続き使用することは出来ますが、Bean Validationで提供されるアノテーションを使用することを推奨します。

**[手順が必要なケース]**

Hibernate Validatorが提供する以下のいずれかのアノテーションを使用している場合は、次の修正を行うことを推奨します。

* `org.hibernate.validator.constraints.Email`
* `org.hibernate.validator.constraints.NotBlank`
* `org.hibernate.validator.constraints.NotEmpty`

**[修正方法]**

Bean Validationで提供される標準のアノテーションに変更します。

具体的には、アノテーションを利用しているJavaクラスのimport文（FormクラスやEntityクラス等）、及びメッセージ定義ファイルを修正します。

以下にそれぞれの修正例を記載します。
（Javaクラスの例では、Formクラスで利用している場合の例を記載しますが、その他のクラスで利用している場合も同様になります。）

* Formクラス

【修正前】

.. code-block:: java

    import org.hibernate.validator.constraints.Email;
    import org.hibernate.validator.constraints.NotBlank;
    import org.hibernate.validator.constraints.NotEmpty;

    public class UserForm implements Serializable {

        @Email
        private String userMailAddress;

        @NotBlank
        private String userName;

        @NotEmpty
        private String userAddrese;

        // ommited getter and setter
    }

【修正後】

.. code-block:: java

    import javax.validation.constraints.Email;
    import javax.validation.constraints.NotBlank;
    import javax.validation.constraints.NotEmpty;

    public class UserForm implements Serializable {

        @Email
        private String userMailAddress;

        @NotBlank
        private String userName;

        @NotEmpty
        private String userAddrese;

        // ommited getter and setter
    }

* メッセージ定義ファイル

ValidationMessages.propertiesを利用している場合、アノテーションのFQCNを修正してください。

【修正前】

.. code-block:: properties

    ## omitted
    org.hibernate.validator.constraints.Email.message       = not a well-formed email address
    org.hibernate.validator.constraints.NotBlank.message    = may not be empty
    org.hibernate.validator.constraints.NotEmpty.message    = may not be empty


【修正後】

.. code-block:: properties

    ## omitted
    javax.validation.constraints.Email.message              = not a well-formed email address
    javax.validation.constraints.NotBlank.message           = may not be empty
    javax.validation.constraints.NotEmpty.message           = may not be empty

.. note::

    Hibernate Validator 6.xでは、いくつかのアノテーションのデフォルトメッセージも変更されています。
    アプリケーションのValidationMessages.propertiesにメッセージを定義していない場合（Hibernate Validatorが用意するデフォルトメッセージを利用している場合）、出力されるメッセージが変更されます。
    テストコードでメッセージをアサートしている場合などは、必要に応じて修正を行ってください。
    Hibernate Validator 6.xで用意されるデフォルトメッセージは、開発ガイドラインの `Hibernate Validatorが用意するデフォルトメッセージ <http://terasolunaorg.github.io/guideline/5.5.1.RELEASE/ja/ArchitectureInDetail/WebApplicationDetail/Validation.html#validation-default-message-in-hibernate-validator>`_ をご参照ください。


[Step 36] Bean Validation 2.0より標準でコレクション内の値の入力チェックが可能になったことへの対応
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

5.4.1以前でサポートしていたBean Validation 1.1(Hibernate Validator 5.x)では、コレクション内の値に対して入力チェックを行うためには、
5.4.1の開発ガイドラインの `コレクション内の値をBean Validationのアノテーションを使用してチェックする方法 <http://terasolunaorg.github.io/guideline/5.4.1.RELEASE/ja/ArchitectureInDetail/WebApplicationDetail/Validation.html#validation-for-parameter-object-in-collection-corresponding-annotation>`_ のように、
独自アノテーションやラッパークラスを作成する必要がありました。

5.5.1でサポートするBean Validation 2.0(Hibernate Validator 6.x)より、Bean Validation 2.0の標準仕様として、\ ``List<@NotNull String>``\のように、コレクション内の各値に対してBean ValidationやHibernate Validatorのアノテーションを付与し、チェックすることが可能になりました。

共通ライブラリで提供されるアノテーションも、同様にコレクション内の各値に付与してチェックすることが可能になりました。

**[手順が必要なケース]**

この手順の適用は任意ですが、以下のケースに当てはまる場合は、次の修正を行うことを推奨します。

* 5.4.1の開発ガイドラインの `Java SE 8とHibernate Validator 5.2+による実装 <http://terasolunaorg.github.io/guideline/5.4.1.RELEASE/ja/ArchitectureInDetail/WebApplicationDetail/Validation.html#java-se-8hibernate-validator-5-2>`_ に基づく入力チェックを行っている場合
* 5.4.1の開発ガイドラインの `Java Beanを使ったStringのラッパークラスによる実装 <http://terasolunaorg.github.io/guideline/5.4.1.RELEASE/ja/ArchitectureInDetail/WebApplicationDetail/Validation.html#java-beanstring>`_ に基づく入力チェックを行っている場合

**[修正方法：Java SE 8とHibernate Validator 5.2+による実装に基づく入力チェックを行っている場合]**

5.4.1の開発ガイドラインの `Java SE 8とHibernate Validator 5.2+による実装 <http://terasolunaorg.github.io/guideline/5.4.1.RELEASE/ja/ArchitectureInDetail/WebApplicationDetail/Validation.html#java-se-8hibernate-validator-5-2>`_ で紹介しているような「\ ``TYPE_USE``\」を使用し、型指定部分に付加できるアノテーションを削除し、Bean Validation 2.0に準拠したアノテーションを利用します。
以下では、5.4.1の開発ガイドラインで紹介している、共通ライブラリが提供している\ ``@ExistInCodeList``\をラップし、型指定部分に付加できる\ ``@ExistInCodeListForTypeArgument``\を実装している場合の修正例を記載します。

【修正前】

利用箇所

.. code-block:: java

    import javax.validation.Valid;

    import com.example.common.validation.ExistInCodeListForTypeArgument;

    public class SampleForm {

        @Valid
        private List<@ExistInCodeListForTypeArgument(codeListId = "CL_ROLE") String> roles;
        // ommited

    }

【修正後】

* \ ``@ExistInCodeListForTypeArgument``\を削除します。

利用箇所

* \ ``List``\内の要素値に対する入力チェックを有効にするために付与していた、\ ``javax.validation.Valid``\アノテーションを削除します。
* 型指定部分には、\ ``@ExistInCodeListForTypeArgument``\の代わりに\ ``@ExistInCodeList``\を付与します。

.. code-block:: java

    import org.terasoluna.gfw.common.codelist.ExistInCodeList;

    public class SampleForm {

        private List<@ExistInCodeList(codeListId = "CL_ROLE") String> roles;
        // ommited

    }

本ガイドで紹介している以外のアノテーションであっても、\ ``@Target``\に\ ``TYPE_USE``\が指定されているアノテーションについては、本ガイドの修正後と同様に実装することが可能となります。

**[修正方法：Java Beanを使ったStringのラッパークラスによる実装に基づく入力チェックを行っている場合]**

5.4.1の開発ガイドラインの `Java Beanを使ったStringのラッパークラスによる実装 <http://terasolunaorg.github.io/guideline/5.4.1.RELEASE/ja/ArchitectureInDetail/WebApplicationDetail/Validation.html#java-beanstring>`_ で紹介しているネストしたBean及びFormatterを削除し、
5.5.1の開発ガイドラインの `コレクション内の値のチェック <http://terasolunaorg.github.io/guideline/5.5.1.RELEASE/ja/ArchitectureInDetail/WebApplicationDetail/Validation.html#id8>`_ のように実装し直してください。


[Step 37] Bean Validation 2.0より標準で一つのフィールドに同じアノテーションを複数指定できるようになったことへの対応
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

5.4.1以前でサポートしていたBean Validation 1.1(Hibernate Validator 5.x)では、一つのフィールドに同じアノテーションを複数するためには、
5.4.1の開発ガイドラインの `バリデーションのグループ化 <http://terasolunaorg.github.io/guideline/5.4.1.RELEASE/ja/ArchitectureInDetail/WebApplicationDetail/Validation.html#validationgroupvalidation>`_ のコード例のように、\ ``List``\で囲う必要がありました。

5.5.1でサポートするBean Validation 2.0(Hibernate Validator 6.x)より、Bean Validation 2.0の標準仕様として、\ ``List``\で囲うことなく複数指定できるようになりました。

共通ライブラリで提供されるアノテーションも、同様に\ ``List``\で囲うことなく複数指定することが可能になりました。

**[手順が必要なケース]**

この手順の適用は任意ですが、以下のケースに当てはまる場合は、次の修正を行うことを推奨します。

* 5.4.1の開発ガイドラインの `バリデーションのグループ化 <http://terasolunaorg.github.io/guideline/5.4.1.RELEASE/ja/ArchitectureInDetail/WebApplicationDetail/Validation.html#validationgroupvalidation>`_ のコード例のように、一つのフィールドに同じアノテーションを複数するために\ ``List``\で囲んでいる場合

**[修正方法]**

5.4.1の開発ガイドラインの `バリデーションのグループ化 <http://terasolunaorg.github.io/guideline/5.4.1.RELEASE/ja/ArchitectureInDetail/WebApplicationDetail/Validation.html#validationgroupvalidation>`_ で紹介している\ ``UserForm``\クラスの修正例を記載します。

【修正前】

.. code-block:: java

    public class UserForm implements Serializable {

        @NotNull
        @Min.List({
                @Min(value = 18, groups = Chinese.class),
                @Min(value = 20, groups = Japanese.class),
                @Min(value = 21, groups = Singaporean.class)
                })
        @Max(200)
        private Integer age;

        // ommited

    }

【修正後】

.. code-block:: java

    public class UserForm implements Serializable {

        @NotNull
        @Min(value = 18, groups = Chinese.class)
        @Min(value = 20, groups = Japanese.class)
        @Min(value = 21, groups = Singaporean.class)
        @Max(200)
        private Integer age;

        // ommited

    }

本ガイドで紹介している以外のアノテーションであっても、アノテーションに\ ``Repeatable``\が付与されたアノテーションについては、本ガイドの修正後と同様に実装することが可能となります。


[Step 38] Dozerバージョンアップに伴う対応
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

サポートするDozerのバージョンが5.5.1から6.4.1にバージョンアップしました。

バージョンアップに伴い、ソースコード全体に影響する以下の変更が加わりました。

* ライブラリ名称に関わる変更
    - DozerのアーティファクトIDの変更
    - DozerおよびDozer SpringのグループIDの変更
* Dozerを利用するソースコードに関わる変更
    - DozerおよびDozer Springのベースパッケージ名の変更
    - マッピング定義XMLファイルのXMLスキーマを取得するURLの変更

上記のうち、ライブラリ名称に関わる変更は共通ライブラリで対応されており、利用する側での対応は不要です。
Dozerを利用するソースコードに関わる変更に対する対応を行っていただく必要があります。

なお、より理解を深めるためには、\ `DozerのGitHubで公開されているマイグレーションページ <https://github.com/DozerMapper/dozer/tree/6.4.1/docs/asciidoc/migration>`_\を合わせて参照してください。

DozerおよびDozer Springのパッケージ名の変更に伴う対応
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

Dozer 5.5.1からDozer 6.4.1の間で、Dozer及びDozer Springのベースパッケージ名が
\ ``com.github.dozermapper``\に変更され、Dozerのパッケージ名にはコアライブラリであることを明示する\ ``core``\が付与されました。

結果、以下のように整理されました。

* Dozer

\ ``org.dozer``\　⇒　\ ``com.github.dozermapper.core``\ 

* Dozer Spring

\ ``org.dozer.spring``\　⇒　\ ``com.github.dozermapper.spring``\ 

**[手順が必要なケース]**

この手順の適用は必須です。

**[修正方法]**

**Bean定義ファイル**

\ ``DozerBeanMapperFactoryBean``\のパッケージ名を変更します。
ブランクプロジェクトであれば、\ ``applicationContext.xml``\を以下のように修正します。

【修正前】

.. code-block:: xml

    <bean id="beanMapper" class="org.dozer.spring.DozerBeanMapperFactoryBean"> <!-- ### 修正箇所 ### -->
        <property name="mappingFiles"
            value="classpath*:/META-INF/dozer/**/*-mapping.xml" />
    </bean>

【修正後】

.. code-block:: xml

    <bean id="beanMapper" class="com.github.dozermapper.spring.DozerBeanMapperFactoryBean"> <!-- ### 修正箇所 ### -->
        <property name="mappingFiles"
            value="classpath*:/META-INF/dozer/**/*-mapping.xml" />
    </bean>

**Javaファイル（Controllerなど）**

以下のように、変更後のパッケージ名のクラスを利用するように修正してください。
例として、\ ``Mapper``\を利用している場合を記載します。

【修正前】

.. code-block:: java

    import org.dozer.Mapper;

【修正後】

.. code-block:: java

    import com.github.dozermapper.core.Mapper;

上記は\ ``Mapper``\を利用している場合の例になりますが、
例えば\ ``DozerConverter``\を拡張したカスタムコンバーターを作成している場合などでは、\ ``Mapper``\を利用している箇所以外も
同様にパッケージ名を修正する対応が必要になります。


マッピング定義XMLファイルのXMLスキーマURLに伴う対応
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

Dozer 6.1.0から、マッピング定義XMLファイルのXMLスキーマURLが変更されました。

**[手順が必要なケース]**

マッピング定義XMLファイル(``src/main/resources/META-INF/dozer/(任意の値)-mapping.xml``)を作成している場合、この手順の適用は必須です。

**[修正方法]**

DozerのXMLスキーマURLを以下のように修正してください。

【修正前】

.. code-block:: xml

    <?xml version="1.0" encoding="UTF-8"?>
    <!-- ### 修正箇所 ここから ### -->
    <mappings xmlns="http://dozer.sourceforge.net"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://dozer.sourceforge.net http://dozer.sourceforge.net/schema/beanmapping.xsd">
    <!-- ### 修正箇所 ここまで ### -->
    <!-- omitted -->

【修正後】

.. code-block:: xml

    <?xml version="1.0" encoding="UTF-8"?>
    <!-- ### 修正箇所 ここから ### -->
    <mappings xmlns="http://dozermapper.github.io/schema/bean-mapping"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://dozermapper.github.io/schema/bean-mapping https://dozermapper.github.io/schema/bean-mapping.xsd">
    <!-- ### 修正箇所 ここまで ### -->
    <!-- omitted -->


[Step 39] マッピング定義XMLファイルの解析にJAXBが使われるようになったことに伴う対応
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Dozer 6.3.0から、マッピング定義XMLファイルの解析にJAXBが使われるようになりました。

これにより、既存のマッピング定義XMLファイルの一部の記述がJAXBでは正常に処理されず、不具合が発生する可能性があります。

例として、Dozer 6.2.0以前では無視されていたマッピング定義XMLファイルのコンテンツ（タグ内の値）の前後に存在する改行コードが、
Dozer 6.3.0以降では値として読み取られるようになった事象を確認しています。

この事象を回避する方法を以下に示します。

**[修正方法]**

タグ内の不要な改行を削除します。

【修正前】

.. code-block:: xml

    <copy-by-reference>
        org.terasoluna.tourreservation.domain.model.*
    </copy-by-reference>

【修正後】

.. code-block:: xml

    <copy-by-reference>org.terasoluna.tourreservation.domain.model.*</copy-by-reference>

**[備考]**

Java 11を利用する場合、JAXBを利用するための設定が必要となります。開発ガイドラインの `JAXBの削除 <http://terasolunaorg.github.io/guideline/5.5.1.RELEASE/ja/Appendix/Java11Changes.html#jaxb>`_ を合わせて参照してください。


[Step 40] 単方向マッピングのバグが修正されたことに伴う対応
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Dozer 6.1.0以前では、同名フィールドは\ ``<mapping>``\タグの\ ``type``\属性に\ ``one-way``\を付与しても正常に単方向マッピングとならず、逆方向でもマッピングされるバグが存在します。
TERASOLUNA Server Framework for Java 5.4.X以前はDozer 6.1.0以前のバージョンを使用しているため、バグの影響を受けていました。

具体的には、\ ``<mapping>``\タグの\ ``type``\属性に\ ``one-way``\を付与した場合、フィールドが別名であれば正常に単方向マッピングとなりますが、それ以外の項目は双方向マッピングされていました。

詳細は、開発ガイドラインの `単方向・双方向マッピング <http://terasolunaorg.github.io/guideline/5.5.1.RELEASE/ja/ArchitectureInDetail/GeneralFuncDetail/Dozer.html#id5>`_ の
Note「Dozer 6.1.0以前のバージョンに存在する単方向マッピングのバグについて」を参照してください。

**[手順が必要なケース]**

以下の条件をすべて満たす場合、本バグ修正の影響がないことを確認してください。

* 単方向マッピングを利用している
* 同名フィールドをマッピングしている

上記に当てはまる場合、本来実現したい動作が以下のどちらに当てはまるかを確認してください。

* 全てのフィールドを単方向マッピングにしたい
* 異名フィールドのみ単方向マッピングにしたい（Dozer 6.1.0以前と同様の動作を実現したい）

前者の場合、修正は不要です。
後者の場合、以下のように修正してください。

**[修正方法]**

\ ``<mapping>``\タグの\ ``type``\属性から\ ``one-way``\を削除し、
単方向マッピングにしたいフィールドの\ ``<field>``\タグの\ ``type``\属性に\ ``one-way``\を付与してください。

【修正前】

.. code-block:: xml

    <mapping type="one-way">
        <class-a>xxx.Source</class-a>
        <class-b>xxx.Destination</class-b>
        <field>
            <a>SourceName</a>
            <b>DestinationName</b>
        </field>
    </mapping>

【修正後】

.. code-block:: xml

    <mapping>
        <class-a>xxx.Source</class-a>
        <class-b>xxx.Destination</class-b>
        <field type="one-way">
            <a>SourceName</a>
            <b>DestinationName</b>
        </field>
    </mapping>


[Step 41] JSR-310 Date and Time APIが提供する一部のクラスのマッピングがサポートされたことに伴う対応
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Dozer 6.4.0から、JSR-310 Date and Time APIが提供する以下のクラスのマッピングがサポートされました。

* ``java.time.LocalDate``
* ``java.time.LocalTime``
* ``java.time.LocalDateTime``
* ``java.time.OffsetTime``
* ``java.time.OffsetDateTime``
* ``java.time.ZonedDateTime``

上記のクラスをマッピングするために独自にカスタムコンバーターを作成していた場合、カスタムコンバーターが不要となります。

なお、上記6クラス以外をマッピングする場合は、従来通りカスタムコンバーターを作成する必要があります。

**[手順が必要なケース]**

この手順の適用は任意ですが、以下のケースに当てはまる場合は、次の修正を行うことを推奨します。

* 上記のクラスをマッピングするために独自にカスタムコンバーターを作成していた場合

**[修正方法]**

開発ガイドラインの `カスタムコンバーターの作成 <http://terasolunaorg.github.io/guideline/5.5.1.RELEASE/ja/ArchitectureInDetail/GeneralFuncDetail/Dozer.html#how-to-make-customconverter-label>`_ で作成した
カスタムコンバーター、及び作成したカスタムコンバーターをマッピングに利用するための定義を削除してください。

削除後は、Dozer標準のマッピングで従来のカスタムコンバーターの仕様を代替できることを、テスト等実施してご確認ください。

**[備考]**

JSR-310の日付・時刻オブジェクトから文字列への変換において、マッピング定義XMLファイルの\ ``<date-format>``\で指定したフォーマットの妥当性チェックに、本来は\ ``java.time.format.DateTimeFormatter``\が使用されるはずが
\ ``java.text.SimpleDateFormat``\が使用されているため、 `JSR-310で使用できるはずのパターン文字が使用できない不具合 <https://github.com/DozerMapper/dozer/issues/747>`_ が確認されています。

詳細は、開発ガイドラインの `文字列から日付・時刻オブジェクトへのマッピング <http://terasolunaorg.github.io/guideline/5.5.1.RELEASE/ja/ArchitectureInDetail/GeneralFuncDetail/Dozer.html#beanconverter-string-and-datetime>`_ のWarningを参照してください。


[Step 42] Collection<T>を使用したBean間のマッピングに関する記載の削除に伴う対応
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

5.4.1以前の開発ガイドラインでは `Collectionマッピング <http://terasolunaorg.github.io/guideline/5.4.1.RELEASE/ja/ArchitectureInDetail/GeneralFuncDetail/Dozer.html#collection>`_ のTodoにおいて、
\ ``Collection<T>``\を使用したマッピングは失敗する旨が記載されていました。

実際には、Dozer 5.5.1で\ ``Collection<T>``\を使用したマッピングに対応されたため、TERASOLUNA Server Framework for Java 5.0.0以降を利用している場合、マッピングが可能です。

**[手順が必要なケース]**

この手順の適用は任意ですが、以下のケースに当てはまる場合は、次の修正を行うことを推奨します。

* \ ``Collection<T>``\をDozerを利用せず手動でコピーしている場合

**[修正方法]**

Dozerを利用してマッピングを行うように修正します。

修正後は、Dozer標準のマッピングで\ ``Collection<T>``\のマッピングができることを、テスト等実施してご確認ください。


5.5.1用のAppendix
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
`Eclipse WTP Project of 5.5.1.RELEASE <https://github.com/terasolunaorg/terasoluna-gfw-web-blank/releases/tag/5.5.1.RELEASE>`_ をダウンロードしてください。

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
      - terasoluna-gfw-common-5.5.1.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - terasoluna-gfw-jodatime-5.4.1.RELEASE.jar
      - terasoluna-gfw-jodatime-5.5.1.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - terasoluna-gfw-security-web-5.4.1.RELEASE.jar
      - terasoluna-gfw-security-web-5.5.1.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - terasoluna-gfw-web-5.4.1.RELEASE.jar
      - terasoluna-gfw-web-5.5.1.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - terasoluna-gfw-web-jsp-5.4.1.RELEASE.jar
      - terasoluna-gfw-web-jsp-5.5.1.RELEASE.jar
      - \*
      - \*
      - \*
    * - Spring Framework
      - spring-aop-4.3.14.RELEASE.jar
      - spring-aop-5.1.4.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-aspects-4.3.14.RELEASE.jar
      - spring-aspects-5.1.4.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-beans-4.3.14.RELEASE.jar
      - spring-beans-5.1.4.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-context-4.3.14.RELEASE.jar
      - spring-context-5.1.4.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-context-support-4.3.14.RELEASE.jar
      - spring-context-support-5.1.4.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-core-4.3.14.RELEASE.jar
      - spring-core-5.1.4.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-expression-4.3.14.RELEASE.jar
      - spring-expression-5.1.4.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-jdbc-4.3.14.RELEASE.jar
      - spring-jdbc-5.1.4.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-orm-4.3.14.RELEASE.jar
      - spring-orm-5.1.4.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-tx-4.3.14.RELEASE.jar
      - spring-tx-5.1.4.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-web-4.3.14.RELEASE.jar
      - spring-web-5.1.4.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-webmvc-4.3.14.RELEASE.jar
      - spring-webmvc-5.1.4.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - \-
      - spring-jcl-5.1.4.RELEASE.jar
      - \*
      - \*
      - \*
    * - Spring Data Commons
      - spring-data-commons-1.13.7.RELEASE.jar
      - spring-data-commons-2.1.4.RELEASE.jar
      - \*
      - \*
      - \*
    * - Spring Security
      - spring-security-acl-4.2.4.RELEASE.jar
      - spring-security-acl-5.1.3.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-security-config-4.2.4.RELEASE.jar
      - spring-security-config-5.1.3.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-security-core-4.2.4.RELEASE.jar
      - spring-security-core-5.1.3.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-security-taglibs-4.2.4.RELEASE.jar
      - spring-security-taglibs-5.1.3.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-security-web-4.2.4.RELEASE.jar
      - spring-security-web-5.1.3.RELEASE.jar
      - \*
      - \*
      - \*
    * - MyBatis3
      - mybatis-3.4.5.jar
      - mybatis-3.5.0.jar
      - \
      - \*
      - \
    * - MyBatis Spring
      - mybatis-spring-1.3.1.jar
      - mybatis-spring-2.0.0.jar
      - \
      - \*
      - \
    * - Hibernate
      - hibernate-commons-annotations-5.0.1.Final.jar
      - hibernate-commons-annotations-5.0.4.Final.jar
      - \
      - \
      - \*
    * - 
      - hibernate-core-5.0.12.Final.jar
      - hibernate-core-5.3.7.Final.jar
      - \
      - \
      - \*
    * - 
      - hibernate-entitymanager-5.0.12.Final.jar
      - hibernate-entitymanager-5.3.7.Final.jar
      - \
      - \
      - \*
    * - 
      - hibernate-jpa-2.1-api-1.0.0.Final.jar
      - \-
      - \
      - \
      - \*
    * - 
      - javassist-3.21.0-GA.jar
      - javassist-3.23.1-GA.jar
      - \
      - \
      - \*
    * - 
      - jandex-2.0.0.Final.jar
      - jandex-2.0.5.Final.jar
      - \
      - \
      - \*
    * - Spring Data JPA
      - spring-data-jpa-1.11.7.RELEASE.jar
      - spring-data-jpa-2.1.4.RELEASE.jar
      - \
      - \
      - \*
    * - Aopalliance
      - aopalliance-1.0.jar
      - \-
      - \*
      - \*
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
      - aspectjrt-1.9.2.jar
      - \*
      - \*
      - \*
    * - 
      - aspectjweaver-1.8.10.jar
      - aspectjweaver-1.9.2.jar
      - \*
      - \*
      - \*
    * - Logback
      - logback-classic-1.1.11.jar
      - logback-classic-1.2.3.jar
      - \*
      - \*
      - \*
    * - 
      - logback-core-1.1.11.jar
      - logback-core-1.2.3.jar
      - \*
      - \*
      - \*
    * - Jackson
      - jackson-annotations-2.8.0.jar
      - jackson-annotations-2.9.0.jar
      - \*
      - \*
      - \*
    * - 
      - jackson-core-2.8.10.jar
      - jackson-core-2.9.8.jar
      - \*
      - \*
      - \*
    * - 
      - jackson-databind-2.8.10.jar
      - jackson-databind-2.9.8.jar
      - \*
      - \*
      - \*
    * - 
      - jackson-datatype-joda-2.8.10.jar
      - jackson-datatype-joda-2.9.8.jar
      - \*
      - \*
      - \*
    * - 
      - jackson-datatype-jsr310-2.8.10.jar
      - jackson-datatype-jsr310-2.9.8.jar
      - \*
      - \*
      - \*
    * - ClassMate
      - classmate-1.3.4.jar
      - classmate-1.4.0.jar
      - \*
      - \*
      - \*
    * - Dom4J
      - dom4j-1.6.1.jar
      - dom4j-2.1.1.jar
      - \
      - \
      - \*
    * - Hibernate Validator
      - hibernate-validator-5.3.5.Final.jar
      - hibernate-validator-6.0.14.Final.jar
      - \*
      - \*
      - \*
    * - Dozer
      - dozer-5.5.1.jar
      - \-
      - \*
      - \*
      - \*
    * - 
      - dozer-spring-5.5.1.jar
      - \-
      - \*
      - \*
      - \*
    * - 
      - \-
      - dozer-core-6.4.1.jar
      - \*
      - \*
      - \*
    * - 
      - \-
      - dozer-spring4-6.4.1.jar
      - \*
      - \*
      - \*
    * - Bean Validation API
      - validation-api-1.1.0.Final.jar
      - validation-api-2.0.1.Final.jar
      - \*
      - \*
      - \*
    * - Jboss Logging
      - jboss-logging-3.3.1.Final.jar
      - jboss-logging-3.3.2.Final.jar
      - \*
      - \*
      - \*
    * - Jboss Transaction
      - \-
      - jboss-transaction-api_1.2_spec-1.1.1.Final.jar
      - \
      - \
      - \*
    * - Apache Commons
      - commons-dbcp2-2.1.1.jar
      - commons-dbcp2-2.5.0.jar
      - \*
      - \*
      - \*
    * - 
      - commons-lang3-3.5.jar
      - commons-lang3-3.8.1.jar
      - \*
      - \*
      - \*
    * - 
      - commons-pool2-2.4.2.jar
      - commons-pool2-2.6.0.jar
      - \*
      - \*
      - \*
    * - Apache Commons Digester
      - commons-digester-2.1.jar
      - commons-digester-2.0.jar
      - \*
      - \*
      - \*
    * - Apache Commons IO
      - commons-io-2.5.jar
      - commons-io-2.6.jar
      - \*
      - \*
      - \*
    * - Apache Geronimo Specs
      - geronimo-jta_1.1_spec-1.1.1.jar
      - \-
      - \
      - \
      - \*
    * - Joda Time
      - joda-time-2.9.9.jar
      - joda-time-2.10.1.jar
      - \*
      - \*
      - \*
    * - Jadira Usertype
      - usertype.core-5.0.0.GA.jar
      - usertype.core-6.0.1.GA.jar
      - \
      - \
      - \*
    * - 
      - usertype.spi-5.0.0.GA.jar
      - usertype.spi-6.0.1.GA.jar
      - \
      - \
      - \*
    * - Tomcat
      - tomcat-el-api-8.5.20.jar
      - tomcat-el-api-9.0.10.jar
      - \*
      - \*
      - \*
    * - 
      - tomcat-jsp-api-8.5.20.jar
      - tomcat-jsp-api-9.0.10.jar
      - \*
      - \*
      - \*
    * - 
      - tomcat-servlet-api-8.5.20.jar
      - tomcat-servlet-api-9.0.10.jar
      - \*
      - \*
      - \*
    * - Byte Buddy
      - \-
      - byte-buddy-1.9.7.jar
      - \
      - \
      - \*
    * - Objenesis
      - \-
      - objenesis-2.6.jar
      - \*
      - \*
      - \*
    * - Javax
      - \-
      - javax.activation-api-1.2.0.jar
      - \*
      - \*
      - \*
    * - 
      - \-
      - javax.persistence-api-2.2.jar
      - \
      - \
      - \*
    * - 
      - \-
      - jaxb-api-2.3.1.jar
      - \*
      - \*
      - \*
    * - Google Guava
      - guava-20.0.jar
      - guava-27.0.1-jre.jar
      - \*
      - \*
      - \*
    * - 
      - \-
      - failureaccess-1.0.1.jar
      - \*
      - \*
      - \*
    * - 
      - \-
      - listenablefuture-9999.0-empty-to-avoid-conflict-with-guava.jar
      - \*
      - \*
      - \*
    * - Google Code
      - \-
      - jsr305-3.0.2.jar
      - \*
      - \*
      - \*
    * - Google ErrorProne
      - \-
      - error_prone_annotations-2.2.0.jar
      - \*
      - \*
      - \*
    * - Google J2ObjC
      - \-
      - j2objc-annotations-1.1.jar
      - \*
      - \*
      - \*
    * - Checker Qual
      - \-
      - checker-qual-2.5.2.jar
      - \*
      - \*
      - \*
    * - Animal Sniffer Annotations
      - \-
      - animal-sniffer-annotations-1.17.jar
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
      - spring-test-5.1.4.RELEASE.jar
      - \*
      - \*
      - \*
    * - Apache Commons Codec
      - commons-codec-1.10.jar
      - commons-codec-1.11.jar
      - \*
      - \*
      - \*
    * - Tomcat Embed El
      - tomcat-embed-el-8.5.20.jar
      - tomcat-embed-el-9.0.10.jar
      - \*
      - \*
      - \*
    * - Mockito Core
      - mockito-core-1.10.19.jar
      - mockito-core-2.23.4.jar
      - \*
      - \*
      - \*
    * - Byte Buddy
      - \-
      - byte-buddy-1.9.7.jar
      - \*
      - \*
      - \
    * - 
      - \-
      - byte-buddy-agent-1.9.7.jar
      - \*
      - \*
      - \*
    * - Objenesis
      - objenesis-2.5.1.jar
      - \-
      - \*
      - \*
      - \*
    * - H2 Database Engine
      - h2-1.4.196.jar
      - h2-1.4.197.jar
      - \
      - \*
      - \*
    * - Google Code
      - gson-2.8.1.jar
      - \-
      - \*
      - \*
      - \*
    * - Apache HTTPClient
      - httpclient-4.5.3.jar
      - httpclient-4.5.6.jar
      - \*
      - \*
      - \*
    * - 
      - httpcore-4.4.6.jar
      - httpcore-4.4.10.jar
      - \*
      - \*
      - \*
    * - 
      - httpmime-4.5.3.jar
      - \-
      - \*
      - \*
      - \*
    * - Selenium
      - selenium-api-2.53.1.jar
      - selenium-api-3.14.0.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-chrome-driver-2.53.1.jar
      - selenium-chrome-driver-3.14.0.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-edge-driver-2.53.1.jar
      - selenium-edge-driver-3.14.0.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-firefox-driver-2.53.1.jar
      - selenium-firefox-driver-3.14.0.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-ie-driver-2.53.1.jar
      - selenium-ie-driver-3.14.0.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-java-2.53.1.jar
      - selenium-java-3.14.0.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-leg-rc-2.53.1.jar
      - \-
      - \*
      - \*
      - \*
    * - 
      - \-
      - selenium-opera-driver-3.14.0.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-remote-driver-2.53.1.jar
      - selenium-remote-driver-3.14.0.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-safari-driver-2.53.1.jar
      - selenium-safari-driver-3.14.0.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-support-2.53.1.jar
      - selenium-support-3.14.0.jar
      - \*
      - \*
      - \*
    * - HtmlUnit
      - htmlunit-2.21.jar
      - \-
      - \*
      - \*
      - \*
    * - 
      - htmlunit-core-js-2.17.jar
      - \-
      - \*
      - \*
      - \*
    * - 
      - htmlunit-driver-2.21.jar
      - \-
      - \*
      - \*
      - \*
    * - 
      - httpmime-4.5.3.jar
      - \-
      - \*
      - \*
      - \*
    * - 
      - neko-htmlunit-2.21.jar
      - \-
      - \*
      - \*
      - \*
    * - Xalan
      - xalan-2.7.2.jar
      - \-
      - \*
      - \*
      - \*
    * - 
      - serializer-2.7.2.jar
      - \-
      - \*
      - \*
      - \*
    * - Xerces
      - xercesImpl-2.11.0.jar
      - \-
      - \*
      - \*
      - \*
    * - XML APIs
      - xml-apis-1.4.01.jar
      - \-
      - \*
      - \*
      - \*
    * - CGLib
      - cglib-nodep-2.1_3.jar
      - \-
      - \*
      - \*
      - \*
    * - CSS Parser
      - cssparser-0.9.18.jar
      - \-
      - \*
      - \*
      - \*
    * - SAC
      - sac-1.3.jar
      - \-
      - \*
      - \*
      - \*
    * - Jetty
      - jetty-client-9.4.6.v20170531.jar
      - \-
      - \*
      - \*
      - \*
    * - 
      - jetty-http-9.4.6.v20170531.jar
      - \-
      - \*
      - \*
      - \*
    * - 
      - jetty-io-9.4.6.v20170531.jar
      - \-
      - \*
      - \*
      - \*
    * - 
      - jetty-util-9.4.6.v20170531.jar
      - \-
      - \*
      - \*
      - \*
    * - JNA
      - jna-4.2.2.jar
      - \-
      - \*
      - \*
      - \*
    * - 
      - jna-platform-4.1.0.jar
      - \-
      - \*
      - \*
      - \*
    * - Netty
      - netty-3.5.7.Final.jar
      - \-
      - \*
      - \*
      - \*
    * - Webbit
      - websocket-api-9.4.6.v20170531.jar
      - \-
      - \*
      - \*
      - \*
    * - 
      - websocket-client-9.4.6.v20170531.jar
      - \-
      - \*
      - \*
      - \*
    * - 
      - websocket-common-9.4.6.v20170531.jar
      - \-
      - \*
      - \*
      - \*
    * - Squareup
      - \-
      - okhttp-3.10.0.jar
      - \*
      - \*
      - \*
    * - 
      - \-
      - okio-1.14.1.jar
      - \*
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
      - terasoluna-gfw-common-5.5.1.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - terasoluna-gfw-jodatime-5.4.1.RELEASE-sources.jar
      - terasoluna-gfw-jodatime-5.5.1.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - terasoluna-gfw-security-web-5.4.1.RELEASE-sources.jar
      - terasoluna-gfw-security-web-5.5.1.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - terasoluna-gfw-web-5.4.1.RELEASE-sources.jar
      - terasoluna-gfw-web-5.5.1.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - terasoluna-gfw-web-jsp-5.4.1.RELEASE-sources.jar
      - terasoluna-gfw-web-jsp-5.5.1.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - Spring Framework
      - spring-aop-4.3.14.RELEASE-sources.jar
      - spring-aop-5.1.4.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-aspects-4.3.14.RELEASE-sources.jar
      - spring-aspects-5.1.4.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-beans-4.3.14.RELEASE-sources.jar
      - spring-beans-5.1.4.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-context-4.3.14.RELEASE-sources.jar
      - spring-context-5.1.4.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-context-support-4.3.14.RELEASE-sources.jar
      - spring-context-support-5.1.4.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-core-4.3.14.RELEASE-sources.jar
      - spring-core-5.1.4.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-expression-4.3.14.RELEASE-sources.jar
      - spring-expression-5.1.4.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-jdbc-4.3.14.RELEASE-sources.jar
      - spring-jdbc-5.1.4.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-orm-4.3.14.RELEASE-sources.jar
      - spring-orm-5.1.4.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-tx-4.3.14.RELEASE-sources.jar
      - spring-tx-5.1.4.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-web-4.3.14.RELEASE-sources.jar
      - spring-web-5.1.4.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-webmvc-4.3.14.RELEASE-sources.jar
      - spring-webmvc-5.1.4.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - \-
      - spring-jcl-5.1.4.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - Spring Data Commons
      - spring-data-commons-1.13.7.RELEASE-sources.jar
      - spring-data-commons-2.1.4.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - Spring Security
      - spring-security-acl-4.2.4.RELEASE-sources.jar
      - spring-security-acl-5.1.3.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-security-config-4.2.4.RELEASE-sources.jar
      - spring-security-config-5.1.3.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-security-core-4.2.4.RELEASE-sources.jar
      - spring-security-core-5.1.3.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-security-taglibs-4.2.4.RELEASE-sources.jar
      - spring-security-taglibs-5.1.3.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-security-web-4.2.4.RELEASE-sources.jar
      - spring-security-web-5.1.3.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - Spring TestContext Framework
      - spring-test-4.3.14.RELEASE-sources.jar
      - spring-test-5.1.4.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - MyBatis3
      - mybatis-3.4.5-sources.jar
      - mybatis-3.5.0-sources.jar
      - \
      - \*
      - \
    * - MyBatis Spring
      - mybatis-spring-1.3.1-sources.jar
      - mybatis-spring-2.0.0-sources.jar
      - \
      - \*
      - \
    * - Hibernate
      - hibernate-commons-annotations-5.0.1.Final-sources.jar
      - hibernate-commons-annotations-5.0.4.Final-sources.jar
      - \
      - \
      - \*
    * - 
      - hibernate-core-5.0.12.Final-sources.jar
      - hibernate-core-5.3.7.Final-sources.jar
      - \
      - \
      - \*
    * - 
      - hibernate-entitymanager-5.0.12.Final-sources.jar
      - hibernate-entitymanager-5.3.7.Final-sources.jar
      - \
      - \
      - \*
    * - 
      - hibernate-jpa-2.1-api-1.0.0.Final-sources.jar
      - \-
      - \
      - \
      - \*
    * - 
      - javassist-3.21.0-GA-sources.jar
      - javassist-3.23.1-GA-sources.jar
      - \
      - \
      - \*
    * - 
      - jandex-2.0.0.Final-sources.jar
      - jandex-2.0.5.Final-sources.jar
      - \
      - \
      - \*
    * - Spring Data JPA
      - spring-data-jpa-1.11.7.RELEASE-sources.jar
      - spring-data-jpa-2.1.4.RELEASE-sources.jar
      - \
      - \
      - \*
    * - Aopalliance
      - aopalliance-1.0-sources.jar
      - \-
      - \*
      - \*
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
      - aspectjrt-1.9.2-sources.jar
      - \*
      - \*
      - \*
    * - 
      - aspectjweaver-1.8.10-sources.jar
      - aspectjweaver-1.9.2-sources.jar
      - \*
      - \*
      - \*
    * - Logback
      - logback-classic-1.1.11-sources.jar
      - logback-classic-1.2.3-sources.jar
      - \*
      - \*
      - \*
    * - 
      - logback-core-1.1.11-sources.jar
      - logback-core-1.2.3-sources.jar
      - \*
      - \*
      - \*
    * - Jackson
      - jackson-annotations-2.8.0-sources.jar
      - jackson-annotations-2.9.0-sources.jar
      - \*
      - \*
      - \*
    * - 
      - jackson-core-2.8.10-sources.jar
      - jackson-core-2.9.8-sources.jar
      - \*
      - \*
      - \*
    * - 
      - jackson-databind-2.8.10-sources.jar
      - jackson-databind-2.9.8-sources.jar
      - \*
      - \*
      - \*
    * - 
      - jackson-datatype-joda-2.8.10-sources.jar
      - jackson-datatype-joda-2.9.8-sources.jar
      - \*
      - \*
      - \*
    * - 
      - jackson-datatype-jsr310-2.8.10-sources.jar
      - jackson-datatype-jsr310-2.9.8-sources.jar
      - \*
      - \*
      - \*
    * - ClassMate
      - classmate-1.3.4-sources.jar
      - classmate-1.4.0-sources.jar
      - \*
      - \*
      - \*
    * - Dom4J
      - dom4j-1.6.1-sources.jar
      - dom4j-2.1.1-sources.jar
      - \
      - \
      - \*
    * - Hibernate Validator
      - hibernate-validator-5.3.5.Final-sources.jar
      - hibernate-validator-6.0.14.Final-sources.jar
      - \*
      - \*
      - \*
    * - Dozer
      - dozer-5.5.1-sources.jar
      - \-
      - \*
      - \*
      - \*
    * - 
      - dozer-spring-5.5.1-sources.jar
      - \-
      - \*
      - \*
      - \*
    * - 
      - \-
      - dozer-core-6.4.1-sources.jar
      - \*
      - \*
      - \*
    * - 
      - \-
      - dozer-spring4-6.4.1-sources.jar
      - \*
      - \*
      - \*
    * - Bean Validation API
      - validation-api-1.1.0.Final-sources.jar
      - validation-api-2.0.1.Final-sources.jar
      - \*
      - \*
      - \*
    * - Jboss Logging
      - jboss-logging-3.3.1.Final-sources.jar
      - jboss-logging-3.3.2.Final-sources.jar
      - \*
      - \*
      - \*
    * - Jboss Transaction
      - \-
      - jboss-transaction-api_1.2_spec-1.1.1.Final-sources.jar
      - \
      - \
      - \*
    * - Apache Commons
      - commons-dbcp2-2.1.1-sources.jar
      - commons-dbcp2-2.5.0-sources.jar
      - \*
      - \*
      - \*
    * - 
      - commons-lang3-3.5-sources.jar
      - commons-lang3-3.8.1-sources.jar
      - \*
      - \*
      - \*
    * - 
      - commons-pool2-2.4.2-sources.jar
      - commons-pool2-2.6.0-sources.jar
      - \*
      - \*
      - \*
    * - Apache Commons Codec
      - commons-codec-1.10-sources.jar
      - commons-codec-1.11-sources.jar
      - \*
      - \*
      - \*
    * - Apache Commons Digester
      - commons-digester-2.1-sources.jar
      - commons-digester-2.0-sources.jar
      - \*
      - \*
      - \*
    * - Apache Commons IO
      - commons-io-2.5-sources.jar
      - commons-io-2.6-sources.jar
      - \*
      - \*
      - \*
    * - Apache Geronimo Specs
      - geronimo-jta_1.1_spec-1.1.1-sources.jar
      - \-
      - \
      - \
      - \*
    * - Joda Time
      - joda-time-2.9.9-sources.jar
      - joda-time-2.10.1-sources.jar
      - \*
      - \*
      - \*
    * - Jadira Usertype
      - usertype.core-5.0.0.GA-sources.jar
      - usertype.core-6.0.1.GA-sources.jar
      - \
      - \
      - \*
    * - 
      - usertype.spi-5.0.0.GA-sources.jar
      - usertype.spi-6.0.1.GA-sources.jar
      - \
      - \
      - \*
    * - Tomcat
      - tomcat-el-api-8.5.20-sources.jar
      - tomcat-el-api-9.0.10-sources.jar
      - \*
      - \*
      - \*
    * - 
      - tomcat-jsp-api-8.5.20-sources.jar
      - tomcat-jsp-api-9.0.10-sources.jar
      - \*
      - \*
      - \*
    * - 
      - tomcat-servlet-api-8.5.20-sources.jar
      - tomcat-servlet-api-9.0.10-sources.jar
      - \*
      - \*
      - \*
    * - Tomcat Embed El
      - tomcat-embed-el-8.5.20-sources.jar
      - tomcat-embed-el-9.0.10-sources.jar
      - \*
      - \*
      - \*
    * - Mockito Core
      - mockito-core-1.10.19-sources.jar
      - mockito-core-2.23.4-sources.jar
      - \*
      - \*
      - \*
    * - Byte Buddy
      - \-
      - byte-buddy-1.9.7-sources.jar
      - \*
      - \*
      - \*
    * - 
      - \-
      - byte-buddy-agent-1.9.7-sources.jar
      - \*
      - \*
      - \*
    * - Objenesis
      - objenesis-2.5.1-sources.jar
      - objenesis-2.6-sources.jar
      - \*
      - \*
      - \*
    * - H2 Database Engine
      - h2-1.4.196-sources.jar
      - h2-1.4.197-sources.jar
      - \
      - \*
      - \*
    * - Javax
      - \-
      - javax.activation-api-1.2.0-sources.jar
      - \*
      - \*
      - \*
    * - 
      - \-
      - javax.persistence-api-2.2-sources.jar
      - \
      - \
      - \*
    * - 
      - \-
      - jaxb-api-2.3.1-sources.jar
      - \*
      - \*
      - \*
    * - Google Guava
      - guava-20.0-sources.jar
      - guava-27.0.1-jre-sources.jar
      - \*
      - \*
      - \*
    * - 
      - \-
      - failureaccess-1.0.1-sources.jar
      - \*
      - \*
      - \*
    * - Google Code
      - \-
      - jsr305-3.0.2-sources.jar
      - \*
      - \*
      - \*
    * - 
      - gson-2.8.1-sources.jar
      - \-
      - \*
      - \*
      - \*
    * - Google ErrorProne
      - \-
      - error_prone_annotations-2.2.0-sources.jar
      - \*
      - \*
      - \*
    * - Google J2ObjC
      - \-
      - j2objc-annotations-1.1-sources.jar
      - \*
      - \*
      - \*
    * - Checker Qual
      - \-
      - checker-qual-2.5.2-sources.jar
      - \*
      - \*
      - \*
    * - Animal Sniffer Annotations
      - \-
      - animal-sniffer-annotations-1.17-sources.jar
      - \*
      - \*
      - \*
    * - Apache HTTPClient
      - httpclient-4.5.3-sources.jar
      - httpclient-4.5.6-sources.jar
      - \*
      - \*
      - \*
    * - 
      - httpcore-4.4.6-sources.jar
      - httpcore-4.4.10-sources.jar
      - \*
      - \*
      - \*
    * - 
      - httpmime-4.5.3-sources.jar
      - \-
      - \*
      - \*
      - \*
    * - Selenium
      - selenium-api-2.53.1-sources.jar
      - selenium-api-3.14.0-sources.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-chrome-driver-2.53.1-sources.jar
      - selenium-chrome-driver-3.14.0-sources.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-edge-driver-2.53.1-sources.jar
      - selenium-edge-driver-3.14.0-sources.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-firefox-driver-2.53.1-sources.jar
      - selenium-firefox-driver-3.14.0-sources.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-ie-driver-2.53.1-sources.jar
      - selenium-ie-driver-3.14.0-sources.jar
      - \*
      - \*
      - \*
    * - 
      - \-
      - selenium-java-3.14.0-sources.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-leg-rc-2.53.1-sources.jar
      - \-
      - \*
      - \*
      - \*
    * - 
      - \-
      - selenium-opera-driver-3.14.0-sources.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-remote-driver-2.53.1-sources.jar
      - selenium-remote-driver-3.14.0-sources.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-safari-driver-2.53.1-sources.jar
      - selenium-safari-driver-3.14.0-sources.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-support-2.53.1-sources.jar
      - selenium-support-3.14.0-sources.jar
      - \*
      - \*
      - \*
    * - HtmlUnit
      - htmlunit-2.21-sources.jar
      - \-
      - \*
      - \*
      - \*
    * - 
      - htmlunit-core-js-2.17-sources.jar
      - \-
      - \*
      - \*
      - \*
    * - 
      - htmlunit-driver-2.21-sources.jar
      - \-
      - \*
      - \*
      - \*
    * - 
      - neko-htmlunit-2.21-sources.jar
      - \-
      - \*
      - \*
      - \*
    * - Xalan
      - xalan-2.7.2-sources.jar
      - \-
      - \*
      - \*
      - \*
    * - 
      - serializer-2.7.2-sources.jar
      - \-
      - \*
      - \*
      - \*
    * - Xerces
      - xercesImpl-2.11.0-sources.jar
      - \-
      - \*
      - \*
      - \*
    * - XML APIs
      - xml-apis-1.4.01-sources.jar
      - \-
      - \*
      - \*
      - \*
    * - CSS Parser
      - cssparser-0.9.18-sources.jar
      - \-
      - \*
      - \*
      - \*
    * - SAC
      - sac-1.3-sources.jar
      - \-
      - \*
      - \*
      - \*
    * - Jetty
      - jetty-client-9.4.6.v20170531-sources.jar
      - \-
      - \*
      - \*
      - \*
    * - 
      - jetty-http-9.4.6.v20170531-sources.jar
      - \-
      - \*
      - \*
      - \*
    * - 
      - jetty-io-9.4.6.v20170531-sources.jar
      - \-
      - \*
      - \*
      - \*
    * - 
      - jetty-util-9.4.6.v20170531-sources.jar
      - \-
      - \*
      - \*
      - \*
    * - JNA
      - jna-4.2.2-sources.jar
      - \-
      - \*
      - \*
      - \*
    * - 
      - jna-platform-4.1.0-sources.jar
      - \-
      - \*
      - \*
      - \*
    * - Netty
      - netty-3.5.7.Final-sources.jar
      - \-
      - \*
      - \*
      - \*
    * - Webbit
      - websocket-api-9.4.6.v20170531-sources.jar
      - \-
      - \*
      - \*
      - \*
    * - 
      - websocket-client-9.4.6.v20170531-sources.jar
      - \-
      - \*
      - \*
      - \*
    * - 
      - websocket-common-9.4.6.v20170531-sources.jar
      - \-
      - \*
      - \*
      - \*
    * - Cglib
      - cglib-nodep-2.1_3-sources.jar
      - \-
      - \*
      - \*
      - \*
    * - Squareup
      - \-
      - okhttp-3.10.0-sources.jar
      - \*
      - \*
      - \*
    * - 
      - \-
      - okio-1.14.1-sources.jar
      - \*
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
      - terasoluna-gfw-common-5.5.1.RELEASE
      - \*
      - \*
      - \*
    * - 
      - terasoluna-gfw-jodatime-5.4.1.RELEASE
      - terasoluna-gfw-jodatime-5.5.1.RELEASE
      - \*
      - \*
      - \*
    * - 
      - terasoluna-gfw-security-web-5.4.1.RELEASE
      - terasoluna-gfw-security-web-5.5.1.RELEASE
      - \*
      - \*
      - \*
    * - 
      - terasoluna-gfw-web-5.4.1.RELEASE
      - terasoluna-gfw-web-5.5.1.RELEASE
      - \*
      - \*
      - \*
    * - 
      - terasoluna-gfw-web-jsp-5.4.1.RELEASE
      - terasoluna-gfw-web-jsp-5.5.1.RELEASE
      - \*
      - \*
      - \*
    * - Spring Framework
      - spring-aop-4.3.14.RELEASE
      - spring-aop-5.1.4.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-aspects-4.3.14.RELEASE
      - spring-aspects-5.1.4.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-beans-4.3.14.RELEASE
      - spring-beans-5.1.4.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-context-4.3.14.RELEASE
      - spring-context-5.1.4.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-context-support-4.3.14.RELEASE
      - spring-context-support-5.1.4.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-core-4.3.14.RELEASE
      - spring-core-5.1.4.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-expression-4.3.14.RELEASE
      - spring-expression-5.1.4.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-jdbc-4.3.14.RELEASE
      - spring-jdbc-5.1.4.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-orm-4.3.14.RELEASE
      - spring-orm-5.1.4.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-tx-4.3.14.RELEASE
      - spring-tx-5.1.4.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-web-4.3.14.RELEASE
      - spring-web-5.1.4.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-webmvc-4.3.14.RELEASE
      - spring-webmvc-5.1.4.RELEASE
      - \*
      - \*
      - \*
    * - Spring Data Commons
      - spring-data-commons-1.13.7.RELEASE
      - spring-data-commons-2.1.4.RELEASE
      - \*
      - \*
      - \*
    * - Spring Security
      - spring-security-acl-4.2.4.RELEASE
      - spring-security-acl-5.1.3.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-security-config-4.2.4.RELEASE
      - spring-security-config-5.1.3.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-security-core-4.2.4.RELEASE
      - spring-security-core-5.1.3.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-security-taglibs-4.2.4.RELEASE
      - spring-security-taglibs-5.1.3.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-security-web-4.2.4.RELEASE
      - spring-security-web-5.1.3.RELEASE
      - \*
      - \*
      - \*
    * - Spring TestContext Framework
      - spring-test-4.3.14.RELEASE
      - spring-test-5.1.4.RELEASE
      - \*
      - \*
      - \*
    * - MyBatis3
      - mybatis-3.4.5
      - mybatis-3.5.0
      - \
      - \*
      - \
    * - MyBatis Spring
      - mybatis-spring-1.3.1
      - mybatis-spring-2.0.0
      - \
      - \*
      - \
    * - Hibernate
      - hibernate-commons-annotations-5.0.1.Final
      - hibernate-commons-annotations-5.0.4.Final
      - \
      - \
      - \*
    * - 
      - hibernate-core-5.0.12.Final
      - hibernate-core-5.3.7.Final
      - \
      - \
      - \*
    * - 
      - hibernate-entitymanager-5.0.12.Final
      - hibernate-entitymanager-5.3.7.Final
      - \
      - \
      - \*
    * - 
      - javassist-3.21.0-GA
      - javassist-3.23.1-GA
      - \
      - \
      - \*
    * - 
      - jandex-2.0.0.Final
      - jandex-2.0.5.Final
      - \
      - \
      - \*
    * - Spring Data JPA
      - spring-data-jpa-1.11.7.RELEASE
      - spring-data-jpa-2.1.4.RELEASE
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
      - aspectjrt-1.9.2
      - \*
      - \*
      - \*
    * - 
      - aspectjweaver-1.8.10
      - aspectjweaver-1.9.2
      - \*
      - \*
      - \*
    * - Logback
      - logback-classic-1.1.11
      - logback-classic-1.2.3
      - \*
      - \*
      - \*
    * - 
      - logback-core-1.1.11
      - logback-core-1.2.3
      - \*
      - \*
      - \*
    * - Jackson
      - jackson-annotations-2.8.0
      - jackson-annotations-2.9.0
      - \*
      - \*
      - \*
    * - 
      - jackson-core-2.8.10
      - jackson-core-2.9.8
      - \*
      - \*
      - \*
    * - 
      - jackson-databind-2.8.10
      - jackson-databind-2.9.8
      - \*
      - \*
      - \*
    * - 
      - jackson-datatype-joda-2.8.10
      - jackson-datatype-joda-2.9.8
      - \*
      - \*
      - \*
    * - 
      - jackson-datatype-jsr310-2.8.10
      - jackson-datatype-jsr310-2.9.8
      - \*
      - \*
      - \*
    * - ClassMate
      - classmate-1.3.4
      - classmate-1.4.0
      - \*
      - \*
      - \*
    * - Dom4J
      - dom4j-1.6.1
      - dom4j-2.1.1
      - \
      - \
      - \*
    * - Hibernate Validator
      - hibernate-validator-5.3.5.Final
      - hibernate-validator-6.0.14.Final
      - \*
      - \*
      - \*
    * - Bean Validation API
      - validation-api-1.1.0.Final
      - validation-api-2.0.1.Final
      - \*
      - \*
      - \*
    * - Jboss Logging
      - jboss-logging-3.3.1.Final
      - jboss-logging-3.3.2.Final
      - \*
      - \*
      - \*
    * - Apache Commons
      - commons-dbcp2-2.1.1
      - commons-dbcp2-2.5.0
      - \*
      - \*
      - \*
    * - 
      - commons-pool2-2.4.2
      - commons-pool2-2.6.0
      - \*
      - \*
      - \*
    * - 
      - commons-lang3-3.5
      - commons-lang3-3.8.1
      - \*
      - \*
      - \*
    * - Apache Commons Codec
      - commons-codec-1.10
      - commons-codec-1.11
      - \*
      - \*
      - \*
    * - Apache Commons Digester
      - commons-digester-2.1
      - commons-digester-2.0
      - \*
      - \*
      - \*
    * - Apache Commons IO
      - commons-io-2.5
      - commons-io-2.6
      - \*
      - \*
      - \*
    * - Joda Time
      - joda-time-2.9.9
      - joda-time-2.10.1
      - \*
      - \*
      - \*
    * - Jadira Usertype
      - usertype.core-5.0.0.GA
      - usertype.core-6.0.1.GA
      - \
      - \
      - \*
    * - 
      - usertype.spi-5.0.0.GA
      - usertype.spi-6.0.1.GA
      - \
      - \
      - \*
    * - Tomcat
      - tomcat-el-api-8.5.20
      - tomcat-el-api-9.0.10
      - \*
      - \*
      - \*
    * - 
      - tomcat-jsp-api-8.5.20
      - tomcat-jsp-api-9.0.10
      - \*
      - \*
      - \*
    * - 
      - tomcat-servlet-api-8.5.20
      - tomcat-servlet-api-9.0.10
      - \*
      - \*
      - \*
    * - Tomcat Embed El
      - tomcat-embed-el-8.5.20
      - tomcat-embed-el-9.0.10
      - \*
      - \*
      - \*
    * - Mockito Core
      - mockito-core-1.10.19
      - mockito-core-2.23.4
      - \*
      - \*
      - \*
    * - Objenesis
      - objenesis-2.5.1
      - objenesis-2.6
      - \*
      - \*
      - \*
    * - H2 Database Engine
      - h2-1.4.196
      - h2-1.4.197
      - \
      - \*
      - \*
    * - Google Guava
      - guava-20.0
      - guava-27.0.1-jre
      - \*
      - \*
      - \*
    * - Apache HTTPClient
      - httpclient-4.5.3
      - httpclient-4.5.6
      - \*
      - \*
      - \*
    * - 
      - httpcore-4.4.6
      - httpcore-4.4.10
      - \*
      - \*
      - \*
    * - Selenium
      - selenium-api-2.53.1
      - selenium-api-3.14.0
      - \*
      - \*
      - \*
    * - 
      - selenium-chrome-driver-2.53.1
      - selenium-chrome-driver-3.14.0
      - \*
      - \*
      - \*
    * - 
      - selenium-edge-driver-2.53.1
      - selenium-edge-driver-3.14.0
      - \*
      - \*
      - \*
    * - 
      - selenium-firefox-driver-2.53.1
      - selenium-firefox-driver-3.14.0
      - \*
      - \*
      - \*
    * - 
      - selenium-ie-driver-2.53.1
      - selenium-ie-driver-3.14.0
      - \*
      - \*
      - \*
    * - 
      - selenium-remote-driver-2.53.1
      - selenium-remote-driver-3.14.0
      - \*
      - \*
      - \*
    * - 
      - selenium-safari-driver-2.53.1
      - selenium-safari-driver-3.14.0
      - \*
      - \*
      - \*
    * - 
      - selenium-support-2.53.1
      - selenium-support-3.14.0
      - \*
      - \*
      - \*


[Step 7]
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""
Eclipse WTPプロジェクトの設定から参照ライブラリ(以下のjarファイル)を削除してください。

* ``$YOUR_ECLIPSE_WTP_PROJECT/.classpath``
* ``$YOUR_ECLIPSE_WTP_PROJECT/build.xml``

.. tabularcolumns:: |p{0.30\linewidth}|p{0.55\linewidth}|p{0.05\linewidth}|p{0.05\linewidth}|p{0.05\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 30 55 5 5 5

    * - ライブラリ名
      - 削除対象jarファイルのプレフィックス
      - Non
      - MB3
      - JPA
    * - Aopalliance
      - aopalliance-1.0
      - \*
      - \*
      - \*
    * - Cglib
      - cglib-nodep-2.1_3
      - \*
      - \*
      - \*
    * - CSS Parser
      - cssparser-0.9.18
      - \*
      - \*
      - \*
    * - Dozer
      - dozer-5.5.1
      - \*
      - \*
      - \*
    * - 
      - dozer-spring-5.5.1
      - \*
      - \*
      - \*
    * - Apache Geronimo
      - geronimo-jta_1.1_spec-1.1.1
      - \
      - \
      - \*
    * - Google Code
      - gson-2.8.1
      - \*
      - \*
      - \*
    * - Hibernate
      - hibernate-jpa-2.1-api-1.0.0.Final
      - \
      - \
      - \*
    * - HtmlUnit
      - htmlunit-2.21
      - \*
      - \*
      - \*
    * - 
      - htmlunit-core-js-2.17
      - \*
      - \*
      - \*
    * - 
      - htmlunit-driver-2.21
      - \*
      - \*
      - \*
    * - 
      - neko-htmlunit-2.21
      - \*
      - \*
      - \*
    * - Apache HTTPClient
      - httpmime-4.5.3
      - \*
      - \*
      - \*
    * - Jetty
      - jetty-client-9.4.6.v20170531
      - \*
      - \*
      - \*
    * - 
      - jetty-http-9.4.6.v20170531
      - \*
      - \*
      - \*
    * - 
      - jetty-io-9.4.6.v20170531
      - \*
      - \*
      - \*
    * - 
      - jetty-util-9.4.6.v20170531
      - \*
      - \*
      - \*
    * - JNA
      - jna-4.2.2
      - \*
      - \*
      - \*
    * - 
      - jna-platform-4.1.0
      - \*
      - \*
      - \*
    * - Netty
      - netty-3.5.7.Final
      - \*
      - \*
      - \*
    * - SAC
      - sac-1.3
      - \*
      - \*
      - \*
    * - Selenium
      - selenium-leg-rc-2.53.1
      - \*
      - \*
      - \*
    * - Webbit
      - websocket-api-9.4.6.v20170531
      - \*
      - \*
      - \*
    * - 
      - websocket-client-9.4.6.v20170531
      - \*
      - \*
      - \*
    * - 
      - websocket-common-9.4.6.v20170531
      - \*
      - \*
      - \*
    * - Xalan
      - xalan-2.7.2
      - \*
      - \*
      - \*
    * - 
      - serializer-2.7.2
      - \*
      - \*
      - \*
    * - Xerces
      - xercesImpl-2.11.0
      - \*
      - \*
      - \*
    * - XML APIs
      - xml-apis-1.4.01
      - \*
      - \*
      - \*

**[修正方法]**

``.classpath``

.. code-block:: xml

    <!-- ### 以下のクラスパスエントリーの削除が必要 ### -->

    <!-- omitted -->

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/aopalliance-1.0.jar"
        sourcepath="libsrc/aopalliance-1.0-sources.jar" />

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/dozer-5.5.1.jar"
        sourcepath="libsrc/dozer-5.5.1-sources.jar" />

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/dozer-spring-5.5.1.jar"
        sourcepath="libsrc/dozer-spring-5.5.1-sources.jar" />

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/geronimo-jta_1.1_spec-1.1.1.jar"
        sourcepath="libsrc/geronimo-jta_1.1_spec-1.1.1-sources.jar" />

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/hibernate-jpa-2.1-api-1.0.0.Final.jar"
        sourcepath="libsrc/hibernate-jpa-2.1-api-1.0.0.Final-sources.jar" />

    <classpathentry kind="lib"
        path="testlib/cglib-nodep-2.1_3.jar"
        sourcepath="libsrc/cglib-nodep-2.1_3-sources.jar" />

    <classpathentry kind="lib"
        path="testlib/cssparser-0.9.18.jar"
        sourcepath="libsrc/cssparser-0.9.18-sources.jar" />

    <classpathentry kind="lib"
        path="testlib/gson-2.8.1.jar"
        sourcepath="libsrc/gson-2.8.1-sources.jar" />

    <classpathentry kind="lib"
        path="testlib/httpmime-4.5.3.jar"
        sourcepath="libsrc/httpmime-4.5.3-sources.jar" />

    <classpathentry kind="lib"
        path="testlib/htmlunit-2.21.jar"
        sourcepath="libsrc/htmlunit-2.21-sources.jar" />

    <classpathentry kind="lib"
        path="testlib/htmlunit-core-js-2.17.jar"
        sourcepath="libsrc/htmlunit-core-js-2.17-sources.jar" />

    <classpathentry kind="lib"
        path="testlib/htmlunit-driver-2.21.jar"
        sourcepath="libsrc/htmlunit-driver-2.21-sources.jar" />

    <classpathentry kind="lib"
        path="testlib/jetty-client-9.4.6.v20170531.jar"
        sourcepath="libsrc/jetty-client-9.4.6.v20170531-sources.jar" />

    <classpathentry kind="lib"
        path="testlib/jetty-http-9.4.6.v20170531.jar"
        sourcepath="libsrc/jetty-http-9.4.6.v20170531-sources.jar" />

    <classpathentry kind="lib"
        path="testlib/jetty-io-9.4.6.v20170531.jar"
        sourcepath="libsrc/jetty-io-9.4.6.v20170531-sources.jar" />

    <classpathentry kind="lib"
        path="testlib/jetty-util-9.4.6.v20170531.jar"
        sourcepath="libsrc/jetty-util-9.4.6.v20170531-sources.jar" />

    <classpathentry kind="lib"
        path="testlib/jna-4.2.2.jar"
        sourcepath="libsrc/jna-4.2.2-sources.jar" />

    <classpathentry kind="lib"
        path="testlib/jna-platform-4.1.0.jar"
        sourcepath="libsrc/jna-platform-4.1.0-sources.jar" />

    <classpathentry kind="lib"
        path="testlib/neko-htmlunit-2.21.jar"
        sourcepath="libsrc/neko-htmlunit-2.21-sources.jar" />

    <classpathentry kind="lib"
        path="testlib/netty-3.5.7.Final.jar"
        sourcepath="libsrc/netty-3.5.7.Final-sources.jar" />

    <classpathentry kind="lib"
        path="testlib/sac-1.3.jar"
        sourcepath="libsrc/sac-1.3-sources.jar" />

    <classpathentry kind="lib"
        path="testlib/selenium-leg-rc-2.53.1.jar"
        sourcepath="libsrc/selenium-leg-rc-2.53.1-sources.jar" />

    <classpathentry kind="lib"
        path="testlib/serializer-2.7.2.jar"
        sourcepath="libsrc/serializer-2.7.2-sources.jar" />

    <classpathentry kind="lib"
        path="testlib/websocket-api-9.4.6.v20170531.jar"
        sourcepath="libsrc/websocket-api-9.4.6.v20170531-sources.jar" />

    <classpathentry kind="lib"
        path="testlib/websocket-client-9.4.6.v20170531.jar"
        sourcepath="libsrc/websocket-client-9.4.6.v20170531-sources.jar" />

    <classpathentry kind="lib"
        path="testlib/websocket-common-9.4.6.v20170531.jar"
        sourcepath="libsrc/websocket-common-9.4.6.v20170531-sources.jar" />

    <classpathentry kind="lib"
        path="testlib/xalan-2.7.2.jar"
        sourcepath="libsrc/xalan-2.7.2-sources.jar" />

    <classpathentry kind="lib"
        path="testlib/xercesImpl-2.11.0.jar"
        sourcepath="libsrc/xercesImpl-2.11.0-sources.jar" />

    <classpathentry kind="lib"
        path="testlib/xml-apis-1.4.01.jar"
        sourcepath="libsrc/xml-apis-1.4.01-sources.jar" />

    <!-- omitted -->

``build.xml``

.. code-block:: xml

    <!-- ### 以下のクラスパスエントリーの削除が必要 ### -->

    <path id="build.classpath">
        <!-- omitted -->
        <pathelement location="${lib.dir}/aopalliance-1.0.jar"/>
        <pathelement location="${lib.dir}/dozer-5.5.1.jar"/>
        <pathelement location="${lib.dir}/dozer-spring-5.5.1.jar"/>
        <pathelement location="${lib.dir}/geronimo-jta_1.1_spec-1.1.1.jar"/>
        <pathelement location="${lib.dir}/hibernate-jpa-2.1-api-1.0.0.Final.jar"/>
        <!-- omitted -->
    </path>

    <path id="build.test.classpath">
        <!-- omitted -->
        <pathelement location="${testlib.dir}/cglib-nodep-2.1_3.jar"/>
        <pathelement location="${testlib.dir}/cssparser-0.9.18.jar"/>
        <pathelement location="${testlib.dir}/gson-2.8.1.jar"/>
        <pathelement location="${testlib.dir}/httpmime-4.5.3.jar"/>
        <pathelement location="${testlib.dir}/htmlunit-2.21.jar"/>
        <pathelement location="${testlib.dir}/htmlunit-core-js-2.17.jar"/>
        <pathelement location="${testlib.dir}/htmlunit-driver-2.21.jar"/>
        <pathelement location="${testlib.dir}/jetty-client-9.4.6.v20170531.jar"/>
        <pathelement location="${testlib.dir}/jetty-http-9.4.6.v20170531.jar"/>
        <pathelement location="${testlib.dir}/jetty-io-9.4.6.v20170531.jar"/>
        <pathelement location="${testlib.dir}/jetty-util-9.4.6.v20170531.jar"/>
        <pathelement location="${testlib.dir}/jna-4.2.2.jar"/>
        <pathelement location="${testlib.dir}/jna-platform-4.1.0.jar"/>
        <pathelement location="${testlib.dir}/neko-htmlunit-2.21.jar"/>
        <pathelement location="${testlib.dir}/netty-3.5.7.Final.jar"/>
        <pathelement location="${testlib.dir}/sac-1.3.jar"/>
        <pathelement location="${testlib.dir}/selenium-leg-rc-2.53.1.jar"/>
        <pathelement location="${testlib.dir}/serializer-2.7.2.jar"/>
        <pathelement location="${testlib.dir}/websocket-api-9.4.6.v20170531.jar"/>
        <pathelement location="${testlib.dir}/websocket-client-9.4.6.v20170531.jar"/>
        <pathelement location="${testlib.dir}/websocket-common-9.4.6.v20170531.jar"/>
        <pathelement location="${testlib.dir}/xalan-2.7.2.jar"/>
        <pathelement location="${testlib.dir}/xercesImpl-2.11.0.jar"/>
        <pathelement location="${testlib.dir}/xml-apis-1.4.01.jar"/>
        <!-- omitted -->
    </path>


[Step 8]
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

Eclipse WTPプロジェクトの設定に参照ライブラリ(jarファイル以下)を追加してください。

* ``$YOUR_ECLIPSE_WTP_PROJECT/.classpath``
* ``$YOUR_ECLIPSE_WTP_PROJECT/build.xml``

.. tabularcolumns:: |p{0.30\linewidth}|p{0.55\linewidth}|p{0.05\linewidth}|p{0.05\linewidth}|p{0.05\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 30 55 5 5 5

    * - ライブラリ名
      - 追加対象jarファイルのプレフィックス
      - Non
      - MB3
      - JPA
    * - Animal Sniffer Annotations
      - animal-sniffer-annotations-1.17
      - \*
      - \*
      - \*
    * - Byte Buddy
      - byte-buddy-1.9.7
      - \*
      - \*
      - \*
    * - 
      - byte-buddy-agent-1.9.7
      - \*
      - \*
      - \*
    * - Checker Qual
      - checker-qual-2.5.2
      - \*
      - \*
      - \*
    * - Dozer
      - dozer-core-6.4.1
      - \*
      - \*
      - \*
    * - 
      - dozer-spring4-6.4.1
      - \*
      - \*
      - \*
    * - Google ErrorProne
      - error_prone_annotations-2.2.0
      - \*
      - \*
      - \*
    * - Google Guava
      - failureaccess-1.0.1
      - \*
      - \*
      - \*
    * - 
      - listenablefuture-9999.0-empty-to-avoid-conflict-with-guava
      - \*
      - \*
      - \*
    * - Google J2ObjC
      - j2objc-annotations-1.1
      - \*
      - \*
      - \*
    * - Javax
      - javax.activation-api-1.2.0
      - \*
      - \*
      - \*
    * - 
      - javax.persistence-api-2.2
      - \
      - \
      - \*
    * - 
      - jaxb-api-2.3.1
      - \*
      - \*
      - \*
    * - Jboss Transaction
      - jboss-transaction-api_1.2_spec-1.1.1.Final
      - \
      - \
      - \*
    * - Google Code
      - jsr305-3.0.2
      - \*
      - \*
      - \*
    * - Squareup
      - okhttp-3.10.0
      - \*
      - \*
      - \*
    * - 
      - okio-1.14.1
      - \*
      - \*
      - \*
    * - Selenium
      - selenium-java-3.14.0
      - \*
      - \*
      - \*
    * - 
      - selenium-opera-driver-3.14.0
      - \*
      - \*
      - \*
    * - Spring Framework
      - spring-jcl-5.1.4.RELEASE
      - \*
      - \*
      - \*

**[修正方法]**

``.classpath``

.. code-block:: xml

    <!-- ### 以下のクラスパスエントリーの追加が必要 ### -->

    <!-- omitted -->
    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/animal-sniffer-annotations-1.17.jar"
        sourcepath="libsrc/animal-sniffer-annotations-1.17-sources.jar" />

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/byte-buddy-1.9.7.jar"
        sourcepath="libsrc/byte-buddy-1.9.7-sources.jar" />

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/checker-qual-2.5.2.jar"
        sourcepath="libsrc/checker-qual-2.5.2-sources.jar" />

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/dozer-core-6.4.1.jar"
        sourcepath="libsrc/dozer-core-6.4.1-sources.jar" />

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/dozer-spring4-6.4.1.jar"
        sourcepath="libsrc/dozer-spring4-6.4.1-sources.jar" />

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/error_prone_annotations-2.2.0.jar"
        sourcepath="libsrc/error_prone_annotations-2.2.0-sources.jar" />

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/failureaccess-1.0.1.jar"
        sourcepath="libsrc/failureaccess-1.0.1-sources.jar" />

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/j2objc-annotations-1.1.jar"
        sourcepath="libsrc/j2objc-annotations-1.1-sources.jar" />

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/javax.activation-api-1.2.0.jar"
        sourcepath="libsrc/javax.activation-api-1.2.0-sources.jar" />

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/javax.persistence-api-2.2.jar"
        sourcepath="libsrc/javax.persistence-api-2.2-sources.jar" />

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/jaxb-api-2.3.1.jar"
        sourcepath="libsrc/jaxb-api-2.3.1-sources.jar" />

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/jboss-transaction-api_1.2_spec-1.1.1.Final.jar"
        sourcepath="libsrc/jboss-transaction-api_1.2_spec-1.1.1.Final-sources.jar" />

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/jsr305-3.0.2.jar"
        sourcepath="libsrc/jsr305-3.0.2-sources.jar" />

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/listenablefuture-9999.0-empty-to-avoid-conflict-with-guava.jar"
        sourcepath="libsrc/listenablefuture-9999.0-empty-to-avoid-conflict-with-guava-sources.jar" />

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/spring-jcl-5.1.4.RELEASE.jar"
        sourcepath="libsrc/spring-jcl-5.1.4.RELEASE-sources.jar" />

    <classpathentry kind="lib"
        path="testlib/byte-buddy-agent-1.9.7.jar"
        sourcepath="libsrc/byte-buddy-agent-1.9.7-sources.jar" />

    <classpathentry kind="lib"
        path="testlib/okhttp-3.10.0.jar"
        sourcepath="libsrc/okhttp-3.10.0-sources.jar" />

    <classpathentry kind="lib"
        path="testlib/okio-1.14.1.jar"
        sourcepath="libsrc/okio-1.14.1-sources.jar" />

    <classpathentry kind="lib"
        path="testlib/selenium-java-3.14.0.jar"
        sourcepath="libsrc/selenium-java-3.14.0-sources.jar" />

    <classpathentry kind="lib"
        path="testlib/selenium-opera-driver-3.14.0.jar"
        sourcepath="libsrc/selenium-opera-driver-3.14.0-sources.jar" />

    <!-- omitted -->

``build.xml``

.. code-block:: xml

    <!-- ### 以下のクラスパスエントリーの追加が必要 ### -->

    <path id="build.classpath">
        <!-- omitted -->
        <pathelement location="${lib.dir}/animal-sniffer-annotations-1.17.jar"/>
        <pathelement location="${lib.dir}/byte-buddy-1.9.7.jar"/>
        <pathelement location="${lib.dir}/checker-qual-2.5.2.jar"/>
        <pathelement location="${lib.dir}/dozer-core-6.4.1.jar"/>
        <pathelement location="${lib.dir}/dozer-spring4-6.4.1.jar"/>
        <pathelement location="${lib.dir}/error_prone_annotations-2.2.0.jar"/>
        <pathelement location="${lib.dir}/failureaccess-1.0.1.jar"/>
        <pathelement location="${lib.dir}/j2objc-annotations-1.1.jar"/>
        <pathelement location="${lib.dir}/javax.activation-api-1.2.0.jar"/>
        <pathelement location="${lib.dir}/javax.persistence-api-2.2.jar"/>
        <pathelement location="${lib.dir}/jaxb-api-2.3.1.jar"/>
        <pathelement location="${lib.dir}/jboss-transaction-api_1.2_spec-1.1.1.Final.jar"/>
        <pathelement location="${lib.dir}/jsr305-3.0.2.jar"/>
        <pathelement location="${lib.dir}/listenablefuture-9999.0-empty-to-avoid-conflict-with-guava.jar"/>
        <pathelement location="${lib.dir}/spring-jcl-5.1.4.RELEASE.jar"/>
        <!-- omitted -->
    </path>

    <path id="build.test.classpath">
        <!-- omitted -->
        <pathelement location="${testlib.dir}/byte-buddy-agent-1.9.7.jar"/>
        <pathelement location="${testlib.dir}/okhttp-3.10.0.jar"/>
        <pathelement location="${testlib.dir}/okio-1.14.1.jar"/>
        <pathelement location="${testlib.dir}/selenium-java-3.14.0.jar"/>
        <pathelement location="${testlib.dir}/selenium-opera-driver-3.14.0.jar"/>
        <!-- omitted -->
    </path>
