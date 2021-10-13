5.7.0から5.7.1への移行ガイド
=====================================

.. only:: html

 .. contents:: 目次
    :depth: 2
    :local:

5.7.1での主な変更点
--------------------

5.7.1での主な変更点は以下の通りです。


* Spring Boot Dependenciesを2.X.Xへ更新
* Spring Frameworkを5.X.Xへ更新
* Spring Securityを5.X.Xへ更新
* Spring Security OAuthを2.X.Xへ更新
* MyBatisを3.X.Xへ更新
* 共通ライブラリの仕様を一部変更
* ブランクプロジェクトの変更

.. migration_overview_5.7.1_spring_boot:
.. migration_overview_5.7.1_java_support
.. migration_overview_5.7.1_spring_fw:
.. migration_overview_5.7.1_spring_security:
.. migration_overview_5.7.1_spring_security_oauth:
.. migration_overview_5.7.1_mybatis:
.. migration_overview_5.7.1_gfw_function:
.. migration_overview_5.7.1_blank:



.. _migration_overview_5.7.1_spring_boot:

Spring Boot Dependenciesを2.X.Xへ更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Spring Boot Dependencies 2.X.Xへ更新しました。

.. _migration_overview_5.7.1_spring_fw:

Spring Frameworkを5.X.Xへ更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Spring Framework 5.X.Xへ更新しました。


.. _migration_overview_5.7.1_spring_security:

Spring Securityを5.X.Xへ更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Spring Security 5.X.Xへ更新しました。


.. _migration_overview_5.7.1_spring_security_oauth:

Spring Security OAuthを2.X.Xへ更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Spring Security OAuth 2.X.X.RELEASEへ更新しました。


.. _migration_overview_5.7.1_mybatis:

MyBatisを3.X.Xへ更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
MyBatis 3.X.Xへ更新しました。この更新にあわせて、MyBatis Springを2.X.Xへ更新しました。


.. _migration_overview_5.7.1_gfw_function:

共通ライブラリの仕様を一部変更
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
共通ライブラリの一部仕様の変更と機能の追加を行いました。

* [\ `#1086 <https://github.com/terasolunaorg/terasoluna-gfw/issues/1086>`_\] Update the version of maven-plugin

.. _migration_overview_5.7.1_blank:

ブランクプロジェクトの変更
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
ブランクプロジェクトの一部設定ファイルを変更しました。

* [\ `single#498 <https://github.com/terasolunaorg/terasoluna-gfw-web-blank/issues/498>`_\ ]
  [\ `multi#548 <https://github.com/terasolunaorg/terasoluna-gfw-web-multi-blank/issues/548>`_\ ] Update the version of maven-plugin


5.7.0から5.7.1への移行手順
--------------------------------------------------------------------------------

移行手順は、以下の通りです。

 .. note:: **凡例**

    | **Required** : 手順の適用は必須
    | **Required by case** : 手順の適用は条件付きで必須
    | **Optional** : 手順の適用を推奨 (必要に応じて手順の適用を実施)
    | **-** : 手順の適用は必要なし

**[全般]**

.. tabularcolumns:: |p{0.10\linewidth}|p{0.30\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 10 45 15 15

    * - ステップ
      - 手順
      - MavenMultiple Projects
      - MavenSingle Project
    * - 1.
      - 依存ライブラリを更新
      - **Required**
      - **Required**


**[共通ライブラリ]**

.. tabularcolumns:: |p{0.10\linewidth}|p{0.30\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 10 45 15 15

    * - ステップ
      - 手順
      - MavenMultiple Projects
      - MavenSingle Project
    * - 2.
      - 共通ライブラリが管理するMavenプラグインの最新化に伴う対応
      - **Required by case**
      - **Required by case**


**[Blank project]**

.. tabularcolumns:: |p{0.10\linewidth}|p{0.30\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 10 45 15 15

    * - ステップ
      - 手順
      - MavenMultiple Projects
      - MavenSingle Project
    * - X.
      - XXX
      - **Required**
      - **Required**


**[Spring Framework]**

.. tabularcolumns:: |p{0.10\linewidth}|p{0.30\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 10 45 15 15

    * - ステップ
      - 手順
      - MavenMultiple Projects
      - MavenSingle Project
    * - X.
      - XXX
      - **Required**
      - **Required**


**[Spring Security]**

.. tabularcolumns:: |p{0.10\linewidth}|p{0.30\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 10 45 15 15

    * - ステップ
      - 手順
      - MavenMultiple Projects
      - MavenSingle Project
    * - X.
      - XXX
      - **Required**
      - **Required**


**[Spring Data]**

.. tabularcolumns:: |p{0.10\linewidth}|p{0.30\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 10 45 15 15

    * - ステップ
      - 手順
      - MavenMultiple Projects
      - MavenSingle Project
    * - X.
      - Spring Data 2.5.0から非推奨となったAPIへの対応
      - **Required by case**
      - **Required by case**


**[JUnit]**

.. tabularcolumns:: |p{0.10\linewidth}|p{0.30\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 10 45 15 15

    * - ステップ
      - 手順
      - MavenMultiple Projects
      - MavenSingle Project
    * - X.
      - XXX
      - **Required**
      - **Required**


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
      - 5.7.0.RELEASE
      - **5.7.1.RELEASE**
      -
    * - Spring Framework
      - 5.3.2.RELEASE
      - **5.X.X**
      -
    * - Spring Data
      - 2.4.2
      - **2.X.X**
      -
    * - Spring Security
      - 5.4.2
      - **5.X.X**
      -
    * - Spring Security OAuth2
      - 2.5.0.RELEASE
      - **2.X.X.RELEASE**
      -
    * - MyBatis3
      - 3.5.6
      - **3.X.X**
      -
    * - MyBatis Spring
      - 2.0.6
      - **2.X.X**
      -
    * - Hibernate Validator
      - 6.1.6.Final
      - **6.X.X.Final**
      -
    * - Jackson
      - 2.11.3
      - **2.X.X**
      -
    * - Joda Time
      - 2.10.9
      - **2.X.X**
      -

**[手順が必要なケース]**

この手順の適用は必須です。


[Step 1-1] Maven Multiple Projectsを利用している場合
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

この更新手順は、`mvn archetype <https://github.com/terasolunaorg/terasoluna-gfw-web-multi-blank>`__
を使用して作成したプロジェクト向けです。

親プロジェクトのPOMファイルの ``version`` を ``5.7.1.RELEASE`` に修正してください。

* (``$YOUR_MULTIPLE_PROJECT_ROOT/pom.xml``)

.. code-block:: xml

    <!-- omitted -->
    <parent>
        <groupId>org.terasoluna.gfw</groupId>
        <artifactId>terasoluna-gfw-parent</artifactId>
        <version>5.7.1.RELEASE</version>                    <!-- ### 修正箇所 ### -->
    </parent>
    <!-- omitted -->


[Step 1-2] Maven Single Projectを利用している場合
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

この更新手順は、`mvn archetype <https://github.com/terasolunaorg/terasoluna-gfw-web-blank>`__
を使用して作成したプロジェクト、又は `release site <https://github.com/terasolunaorg/terasoluna-gfw-web-blank/releases/>`_
からダウンロードしたプロジェクト向けです。

プロジェクトのPOMファイルの ``version`` を ``5.7.1.RELEASE`` に修正してください。

*  (``$YOUR_SINGLE_PROJECT/pom.xml``)

.. code-block:: xml

    <!-- omitted -->
    <parent>
        <groupId>org.terasoluna.gfw</groupId>
        <artifactId>terasoluna-gfw-parent</artifactId>
        <version>5.7.1.RELEASE</version>                    <!-- ### 修正箇所 ### -->
    </parent>
    <!-- omitted -->


[Step 2] 共通ライブラリが管理するMavenプラグインの最新化に伴う対応
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

共通ライブラリが管理するMavenプラグインの最新化を行いました。

バージョンの更新以外に下記の変更を行いました。

* プラグインのバージョンを指定するプロパティ名を\ ``groupId.artifactId.pugin.version``\に変更しました。
* \ ``cargo-maven2-plugin``\の名称を\ ``cargo-maven3-plugin``\に変更しました。
* mvn site コマンド実行時にWarningが発生するため、reporting要素内に\ ``maven-project-info-reports-plugin``\を追加しました。

アプリケーションで独自にプラグインのバージョンを指定していない場合、自動的にアップグレードされビルドの挙動に変更が生じる可能性があります。

最新化されたプラグインのバージョンについては、以下を参照してください。

* \ `変更前：terasoluna-gfw-parent 5.7.0.RELEASEのpom.xml <https://github.com/terasolunaorg/terasoluna-gfw/blob/5.7.0.RELEASE/terasoluna-gfw-parent/pom.xml#L513-L527>`_\
* \ `変更後：terasoluna-gfw-parent 5.7.1.RELEASEのpom.xml <https://github.com/terasolunaorg/terasoluna-gfw/blob/5.7.1.RELEASE/terasoluna-gfw-parent/pom.xml#L513-L527>`_\

**[手順が必要なケース]**

以下のケースに当てはまる場合、ビルドの挙動を確認して必要に応じて修正を行ってください。

* アプリケーションで独自にプラグインのバージョンを指定していない

**[修正方法]**

プラグインごとに対応方法が異なるため、各公式リファレンスを参照して対応してください。

なお、プラグインを5.7.0までのバージョンに戻す場合はterasoluna-gfw-parentのpom.xmlに定義されたプロパティを上書きします。
例えば Maven Dependency Plugin のバージョンを戻す場合は以下のように定義します。

* pom.xml

.. code-block:: xml

    <properties>
        <!-- omitted -->
        <org.apache.maven.plugins.maven-dependency-plugin.version>3.1.2</org.apache.maven.plugins.maven-dependency-plugin.version>  <!-- ### 追加箇所 ### -->
    </properties>


[Step X] Spring Data 2.5.0から非推奨となったAPIへの対応
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Spring Data 2.5.0からいくつかのAPIが非推奨となりました。本フレームワークで利用するものは以下の通りです。

* `JpaRepository#deleteInBatch(Iterable)` メソッド

5.7.0.RELEASEまでの開発ガイドラインでは紹介していませんが、以下のAPIも非推奨となりました。

* `JpaRepository#getOne(ID)` メソッド

Spring Data 2.5.3の非推奨APIについては、以下を参照してください。

* \ `Spring Data 2.5.3のDeprecated API <https://spring.pleiades.io/spring-data/jpa/docs/2.5.3/api/deprecated-list.html>`_\

**[手順が必要なケース]**

以下のケースに当てはまる場合、必要に応じて修正を行ってください。

* 上記の非推奨APIを利用している

**[修正方法]**

Javadocを参考に、非推奨APIを代替APIに置き換えてください。

* \ `JpaRepository#deleteInBatch(Iterable) メソッド <https://spring.pleiades.io/spring-data/jpa/docs/2.5.3/api/org/springframework/data/jpa/repository/JpaRepository.html#deleteInBatch-java.lang.Iterable->`_\
* \ `JpaRepository#getOne(ID) メソッド <https://spring.pleiades.io/spring-data/jpa/docs/2.5.3/api/org/springframework/data/jpa/repository/JpaRepository.html#getOne-ID->`_\

`JpaRepository#getOne(ID)` メソッドの代替APIである `JpaRepository#getById(ID)` メソッドの使用上の注意に関しては `Spring Data提供のインタフェースを継承する <https://terasolunaorg.github.io/guideline/5.7.1.RELEASE/ja/ArchitectureInDetail/DataAccessDetail/DataAccessJpa.html#spring-data>`_ を参照してください。
