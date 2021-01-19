5.6.1から5.7.0への移行ガイド
=====================================

.. only:: html

 .. contents:: 目次
    :depth: 2
    :local:

5.7.0での主な変更点
--------------------

5.7.0での主な変更点は以下の通りです。


* Spring Boot Dependenciesを2.4.1へ更新
* Spring Frameworkを5.3.3へ更新
* Spring Securityを5.4.2へ更新
* Spring Security OAuthを2.5.0へ更新
* MyBatisを3.5.6へ更新
* Hibernate ORMを5.4.27へ更新
* 共通ライブラリの仕様を一部変更
* ブランクプロジェクトの変更

.. migration_overview_5.7.0_spring_boot:
.. migration_overview_5.7.0_java_support
.. migration_overview_5.7.0_spring_fw:
.. migration_overview_5.7.0_spring_security:
.. migration_overview_5.7.0_spring_security_oauth:
.. migration_overview_5.7.0_mybatis:
.. migration_overview_5.7.0_hibernate:
.. migration_overview_5.7.0_gfw_function:
.. migration_overview_5.7.0_blank:



.. _migration_overview_5.7.0_spring_boot:

Spring Boot Dependenciesを2.4.1へ更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Spring Boot Dependencies 2.4.1.RELEASEへ更新しました。

.. _migration_overview_5.7.0_spring_fw:

Spring Frameworkを5.3.3へ更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Spring Framework 5.3.3.RELEASEへ更新しました。


.. _migration_overview_5.7.0_spring_security:

Spring Securityを5.4.2へ更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Spring Security 5.4.2.RELEASEへ更新しました。


.. _migration_overview_5.7.0_spring_security_oauth:

Spring Security OAuthを2.5.0へ更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Spring Security OAuth 2.5.0.RELEASEへ更新しました。


.. _migration_overview_5.7.0_mybatis:

MyBatisを3.5.6へ更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
MyBatis 3.5.6へ更新しました。この更新にあわせて、MyBatis Springを2.0.6へ更新しました。


.. _migration_overview_5.7.0_hibernate:

Hibernate ORMを5.4.27へ更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Hibernate ORM 5.4.27へ更新しました。


.. _migration_overview_5.7.0_gfw_function:

共通ライブラリの仕様を一部変更
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
共通ライブラリの一部仕様の変更と機能の追加を行いました。

* [\ `#996 <https://github.com/terasolunaorg/terasoluna-gfw/issues/996>`_\] Provide ContributorValidationMessages.properties for Japanese locale
* [\ `#1008 <https://github.com/terasolunaorg/terasoluna-gfw/issues/1008>`_\] Make the tag library compatible with Bootstrap v4
* [\ `#1010 <https://github.com/terasolunaorg/terasoluna-gfw/issues/1010>`_\] Update all of Maven plugins managed on terasoluna-gfw
* [\ `#1013 <https://github.com/terasolunaorg/terasoluna-gfw/issues/1013>`_\] @Compare does not support Bean Validation 2.0
* [\ `#1038 <https://github.com/terasolunaorg/terasoluna-gfw/issues/1038>`_\] Switch from Java EE to Jakarta EE.

バグ修正に伴い共通ライブラリの一部仕様を変更しました。

* [\ `#984 <https://github.com/terasolunaorg/terasoluna-gfw/issues/984>`_\] Jadira usertype.core depends on deprecated hibernate-entitymanager.

以前から非推奨となっていたAPIを削除しました。

* [\ `#633 <https://github.com/terasolunaorg/terasoluna-gfw/issues/633>`_\] Consider to remove compatible with spring 3
* [\ `#1031 <https://github.com/terasolunaorg/terasoluna-gfw/issues/1031>`_\] Remove deprecated APIs for a long time

.. _migration_overview_5.7.0_blank:

ブランクプロジェクトの変更
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
ブランクプロジェクトの一部設定ファイルを変更しました。

* [\ `single#295 <https://github.com/terasolunaorg/terasoluna-gfw-web-blank/issues/295>`_\ ]
  [\ `multi#494 <https://github.com/terasolunaorg/terasoluna-gfw-web-multi-blank/issues/494>`_\ ] scope of taglibs-standard-jstlel has been omitted
* [\ `single#436 <https://github.com/terasolunaorg/terasoluna-gfw-web-blank/issues/436>`_\ ]
  [\ `multi#489 <https://github.com/terasolunaorg/terasoluna-gfw-web-multi-blank/issues/489>`_\ ] groupId of Oracle JDBC Driver in Maven Central Repository has bean changed.
* [\ `single#443 <https://github.com/terasolunaorg/terasoluna-gfw-web-blank/issues/443>`_\ ]
  [\ `multi#496 <https://github.com/terasolunaorg/terasoluna-gfw-web-multi-blank/issues/496>`_\ ] Warning about accessing `java.util.TreeMap.comparator` is displayed.
* [\ `single#452 <https://github.com/terasolunaorg/terasoluna-gfw-web-blank/issues/452>`_\ ]
  [\ `multi# <https://github.com/terasolunaorg/terasoluna-gfw-web-multi-blank/issues/>`_\ ] Cannot output some logs at destroying time
* [\ `single#454 <https://github.com/terasolunaorg/terasoluna-gfw-web-blank/issues/>`_\ ]
  [\ `multi#501 <https://github.com/terasolunaorg/terasoluna-gfw-web-multi-blank/issues/501>`_\ ] Switch from Java EE to Jakarta EE.


5.6.1から5.7.0への移行手順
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
      - 共通ライブラリが提供する入力チェック制約アノテーションのデフォルトエラーメッセージに日本語を追加したことに伴う対応
      - **Required by case**
      - **Required by case**
      - **Required by case**
    * - 3.
      - 共通ライブラリから非推奨APIを削除したことに伴う対応
      - **Required by case**
      - **Required by case**
      - **Required by case**
    * - 4.
      - 共通ライブラリの依存関係をJava EEからJakarta EEへ変更したことに伴う対応
      - **Required by case**
      - **Required by case**
      - **Required by case**
    * - 5.
      - 共通ライブラリが管理するMavenプラグインの最新化に伴う対応
      - **Required by case**
      - **Required by case**
      - **Required by case**
    * - 6.
      - 共通ライブラリが提供する入力チェック制約アノテーション `@Compare` のBean Validation 2.0対応に伴う対応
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
    * - 7.
      - アプリケーション終了時のログが一部出力されないことへの対応
      - **Required**
      - **Required**
      - **Required**
    * - 8.
      - taglibs-standard-jstlelの依存スコープを変更
      - **Optional**
      - **Optional**
      - **Optional**
    * - 9.
      - Mavenセントラルリポジトリから取得するOracle JDBCドライバのグループIDを変更
      - **Optional**
      - **Optional**
      - **Optional**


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
    * - 10.
      - Spring 5.3からSpring MVCのパスマッチングにおけるワイルドカードの記述方法が厳格化されたことへの対応
      - **Required by case**
      - **Required by case**
      - **Required by case**
    * - 11.
      - Spring 5.3から `@PathVariable` における拡張子の扱いが変更されたことへの対応
      - **Required by case**
      - **Required by case**
      - **Required by case**
    * - 12.
      - Spring 5.3から非推奨となったAPIへの対応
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
    * - 13.
      - Spring Security OAuth 2.5.0から `DefaultUserAuthenticationConverter#getAuthorities` の可視性が変更されたことへの対応
      - **Required by case**
      - **Required by case**
      - **Required by case**


**[JUnit]**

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
      - JUnit 4.13から非推奨となったAPIへの対応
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
      - 5.6.1.RELEASE
      - **5.7.0.RELEASE**
      -
    * - Spring Framework
      - 5.2.3.RELEASE
      - **5.3.3.RELEASE**
      -
    * - Spring Data
      - 2.2.4.RELEASE
      - **2.4.3.RELEASE**
      -
    * - Spring Security
      - 5.2.1.RELEASE
      - **5.4.2.RELEASE**
      -
    * - Spring Security OAuth2
      - 2.4.0.RELEASE
      - **2.5.0.RELEASE**
      -
    * - MyBatis3
      - 3.5.3
      - **3.5.6**
      -
    * - MyBatis Spring
      - 2.0.3
      - **2.0.6**
      -
    * - Hibernate ORM
      - 5.4.25.Final
      - **5.4.27.Final**
      -
    * - Hibernate Validator
      - 6.0.18.Final
      - **6.1.7.Final**
      -
    * - Jackson
      - 2.10.2
      - **2.11.4**
      -
    * - Joda Time
      - 2.10.5
      - **2.10.6**
      -

**[手順が必要なケース]**

この手順の適用は必須です。


[Step 1-1] Maven Multiple Projectsを利用している場合
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

この更新手順は、`mvn archetype <https://github.com/terasolunaorg/terasoluna-gfw-web-multi-blank>`__
を使用して作成したプロジェクト向けです。

親プロジェクトのPOMファイルの ``version`` を ``5.7.0.RELEASE`` に修正してください。

* (``$YOUR_MULTIPLE_PROJECT_ROOT/pom.xml``)

.. code-block:: xml

    <!-- omitted -->
    <parent>
        <groupId>org.terasoluna.gfw</groupId>
        <artifactId>terasoluna-gfw-parent</artifactId>
        <version>5.7.0.RELEASE</version>                    <!-- ### 修正箇所 ### -->
    </parent>
    <!-- omitted -->


[Step 1-2] Maven Single Projectを利用している場合
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

この更新手順は、`mvn archetype <https://github.com/terasolunaorg/terasoluna-gfw-web-blank>`__
を使用して作成したプロジェクト、又は `release site <https://github.com/terasolunaorg/terasoluna-gfw-web-blank/releases/>`_
からダウンロードしたプロジェクト向けです。

プロジェクトのPOMファイルの ``version`` を ``5.7.0.RELEASE`` にしてください。

*  (``$YOUR_SINGLE_PROJECT/pom.xml``)

.. code-block:: xml

    <!-- omitted -->
    <parent>
        <groupId>org.terasoluna.gfw</groupId>
        <artifactId>terasoluna-gfw-parent</artifactId>
        <version>5.7.0.RELEASE</version>                    <!-- ### 修正箇所 ### -->
    </parent>
    <!-- omitted -->


[Step 2] 共通ライブラリが提供する入力チェック制約アノテーションのデフォルトエラーメッセージに日本語を追加したことに伴う対応
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Hibernate Validator 6.1.0から入力チェックのデフォルトエラーメッセージに日本語が追加されました。
これに伴い、共通ライブラリが提供する制約アノテーションのデフォルトエラーメッセージにも日本語を追加しました。

Hibernate Validatorおよび共通ライブラリが提供するデフォルトエラーメッセージを利用している場合、
日本語ロケール環境で動作すると出力されるエラーメッセージが自動的に日本語化されます。

特にメッセージを英語表記に統一していた場合、意図せず日本語化されてしまうことが不具合となるため注意してください。

**[手順が必要なケース]**

以下のケースに当てはまる場合、必要に応じて修正を行ってください。

* Hibernate Validatorおよび共通ライブラリが提供するデフォルトエラーメッセージを利用しており、アプリケーションを日本語ロケール環境で動作している

**[修正方法]**

エラーメッセージを英語で出力したい場合、以下のいずれかの対応を行なう必要があります。

* アプリケーションを日本語ロケール環境 **以外** で動作する
* アプリケーションのValidationMessages.propertiesに独自に英語のエラーメッセージを定義する

英語のデフォルトエラーメッセージについては、開発ガイドラインの以下を参照してください。

* \ `4.1.4.1.3. Hibernate Validatorが用意するデフォルトメッセージ <http://terasolunaorg.github.io/guideline/5.7.0.RELEASE/ja/ArchitectureInDetail/WebApplicationDetail/Validation.html#validation-default-message-in-hibernate-validator>`_\
* \ `4.1.4.2.4. 共通ライブラリが用意するデフォルトメッセージ <http://terasolunaorg.github.io/guideline/5.7.0.RELEASE/ja/ArchitectureInDetail/WebApplicationDetail/Validation.html#validation-default-message-in-terasoluna-gfw>`_\


[Step 3] 共通ライブラリから非推奨APIを削除したことに伴う対応
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

共通ライブラリから5.1.1までに非推奨となっていたAPIやTERASOLUNA Global Framework 1.xとの互換のためのAPIを削除しました。

これに伴い、アプリケーションで削除された非推奨APIを利用していた場合にはコンパイルエラーが発生します。

削除された非推奨APIについては、以下を参照してください。

* \ `terasoluna-gfw#1031 <https://github.com/terasolunaorg/terasoluna-gfw/issues/1031>`_\

**[手順が必要なケース]**

以下のケースに当てはまる場合、修正を行ってください。

* 削除された非推奨APIを利用している

**[修正方法]**

5.6.1までの各APIのJavadocを参照し、代替APIに置き換えてください。

なお、以下についてご留意ください。

* `TransactionTokenContext#createToken` および `#removeToken` メソッドについては利用すべきユースケースがないと判断し、代替APIを用意していません。
* `RedirectAuthenticationHandler` のデフォルト設定を再現する場合、`DefaultRedirectStrategy#contextRelative` （コンテキスト相対URLでのリダイレクト）を有効にしますが、Spring Security 5.4.0からコンテキストパスを含まないURLが入力された場合に例外をスローするよう変更されているため、例外ハンドリングが必要となります。詳細は \ `spring-security#8399 <https://github.com/spring-projects/spring-security/pull/8399>`_\ を参照してください。


[Step 4] 共通ライブラリの依存関係をJava EEからJakarta EEへ変更したことに伴う対応
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

共通ライブラリで独自に定義している依存関係について、5.6.1まではJava EE 8までに準拠していましたが、5.7.0からJakarta EE 8準拠にアップグレードしました。

これにより、以下のような問題によりデプロイ・リクエスト処理時にエラーが発生する可能性があります。

* Java EEとJakarta EEで依存ライブラリのアーティファクトIDが異なるため、両者が併存してしまう
* アプリケーションを動作するAPサーバによっては、APサーバのライブラリとの競合が発生する

**[手順が必要なケース]**

以下のケースに当てはまる場合、修正を行ってください。

* アプリケーションの依存関係または推移的依存関係により、同一の依存ライブラリが併存している

  | 依存ライブラリについては `mvn dependency:tree` コマンドで確認することができます。
  | 例えば、5.7.0で依存関係に追加された `jakarta.el-api` とアプリケーションが依存する `javax.el-api` が共存していないかを確認します。

* 動作確認の結果、ライブラリ競合によりエラーが発生する

  | アプリケーションまたはAPサーバのログで確認することができます。
  | 例えば、依存ライブラリのバージョン違いにより `NoClassDefFoundError` 等のエラーが発生していないかを確認します。

**[修正方法]**

同一の依存ライブラリが併存しているしている場合、不要なほうを依存関係から除外してください。
依存関係から除外するには以下のような対応を行いますが、詳細はMavenの公式リファレンスを参照してください。

* pom.xmlに依存関係が定義されている場合、不要なライブラリを削除する
* pom.xmlの依存関係から推移的に依存している場合、当該依存関係から不要なライブラリを `exclusions` で除外する
* pom.xmlの複数の依存関係から推移的に依存している場合、不要なライブラリの依存関係を `provided` スコープで定義する

APサーバのライブラリとの競合については、開発ガイドラインの以下を参考に対応してください。

* \ `12.3.1.4. 推移的に解決されるJava EE関連モジュールの競合 <http://terasolunaorg.github.io/guideline/5.7.0.RELEASE/ja/Appendix/Java11Changes.html#java-ee>`_\


[Step 5] 共通ライブラリが管理するMavenプラグインの最新化に伴う対応
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

**TODO まだ実施していない変更**

5.6.1までの共通ライブラリで管理していたMavenプラグインが全体的に古く、Java 11での動作でエラーになる等の不具合があったため、最新化を行ないました。

アプリケーションで独自にプラグインのバージョンを指定していない場合、自動的にアップグレードされビルドの挙動に変更が生じる可能性があります。

最新化されたプラグインのバージョンについては、以下を参照してください。

* \ `変更前：terasoluna-gfw-parent 5.6.1.RELEASEのpom.xml <https://github.com/terasolunaorg/terasoluna-gfw/blob/5.6.1.RELEASE/terasoluna-gfw-parent/pom.xml#L513-L527>`_\
* \ `変更後：terasoluna-gfw-parent 5.7.0.RELEASEのpom.xml <https://github.com/terasolunaorg/terasoluna-gfw/blob/5.7.0.RELEASE/terasoluna-gfw-parent/pom.xml#L512-L526>`_\

**[手順が必要なケース]**

以下のケースに当てはまる場合、ビルドの挙動を確認して必要に応じて修正を行ってください。

* 上記の最新化されたプラグインについて、アプリケーションで独自にバージョンを指定していない場合

**[修正方法]**

プラグインごとに対応方法が異なるため、各公式リファレンスを参照して対応してください。

なお、プラグインを5.6.1までのバージョンに戻す場合はterasoluna-gfw-parentのpom.xmlに定義されたプロパティを上書きします。
例えば Maven Compiler Plugin のバージョンを戻す場合は以下のように定義します。

* pom.xml

.. code-block:: xml

    <properties>
        <!-- omitted -->
        <maven-compiler-plugin.version>3.1</maven-compiler-plugin.version>  <!-- ### 追加箇所 ### -->
    </properties>


[Step 6] 共通ライブラリが提供する入力チェック制約アノテーション `@Compare` のBean Validation 2.0対応に伴う対応
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

5.5.1から共通ライブラリが提供する入力チェック制約アノテーションはBean Validation 2.0に準拠していますが、
相関項目チェックの `@Compare` のみ5.7.0から準拠しました。

これに伴い、同一クラスに `@Compare` を複数付与する場合に `@List` で囲む必要がなくなりました。
これまで通りに `@List` で囲んでも正常に動作します。

詳細は、5.5.1の移行ガイドを参照ください。

* \ `[Step 36] Bean Validation 2.0より標準で一つのフィールドに同じアノテーションを複数指定できるようになったことへの対応 <https://github.com/terasolunaorg/terasoluna-gfw/wiki/Migration-Guide-5.5.1_ja#step-36-bean-validation-20%E3%82%88%E3%82%8A%E6%A8%99%E6%BA%96%E3%81%A7%E4%B8%80%E3%81%A4%E3%81%AE%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89%E3%81%AB%E5%90%8C%E3%81%98%E3%82%A2%E3%83%8E%E3%83%86%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%82%92%E8%A4%87%E6%95%B0%E6%8C%87%E5%AE%9A%E3%81%A7%E3%81%8D%E3%82%8B%E3%82%88%E3%81%86%E3%81%AB%E3%81%AA%E3%81%A3%E3%81%9F%E3%81%93%E3%81%A8%E3%81%B8%E3%81%AE%E5%AF%BE%E5%BF%9C>`_\


[Step 7] アプリケーション終了時のログが一部出力されないことへの対応
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

**TODO まだ実施していない変更**

ブランクプロジェクトベースのアプリケーションでは、アプリケーション終了時に一部のログが出力されないことが分かりました。

Logbackにより自動登録された `LogbackServletContextListener` がアプリケーション終了時に他のリスナより先にLogbackを停止してしまうことが原因であり、
Springのアプリケーションコンテキストを破棄する際のログが出力されない事象が確認されています。

システム運用やトラブル解析に必要な情報が得られない可能性があるため、Logbackが停止されないようブランクプロジェクトの設定を改善しました。

**[手順が必要なケース]**

この手順の適用は必須です。適用しなくてもアプリケーションの動作に問題はありませんが、運用を考慮し必ず適用してください。

**[修正方法]**

Logbackによる `LogbackServletContextListener` 自動登録を無効化し、 **全てのリスナより前に** 登録されるよう変更します。

* web.xml

.. code-block:: xml

    <!-- ### 追加箇所開始 ### -->
    <context-param>
        <param-name>logbackDisableServletContainerInitializer</param-name>
        <param-value>true</param-value>
    </context-param>

    <listener>
        <listener-class>ch.qos.logback.classic.servlet.LogbackServletContextListener</listener-class>
    </listener>
    <!-- ### 追加箇所終了 ### -->

    <listener>
        <listener-class>org.springframework.web.context.ContextLoaderListener</listener-class>
    </listener>


[Step 8] taglibs-standard-jstlelの依存スコープを変更
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

ブランクプロジェクトにデフォルトで定義している依存関係 `taglibs-standard-jstlel` は実行時に必要なライブラリですが、
これまで `compile` スコープで定義されていたため、 `runtime` スコープに変更しました。

**[手順が必要なケース]**

この手順は任意ですが、ブランクプロジェクトに準拠するため修正することを推奨します。

**[修正方法]**

`taglibs-standard-jstlel` を `runtime` スコープに変更します。

* pom.xml

.. code-block:: xml

    <!-- Required only for Tomcat. If run on other J2EE server,
        remove this dependency and use provided tag libraries. -->
    <dependency>
        <groupId>org.apache.taglibs</groupId>
        <artifactId>taglibs-standard-jstlel</artifactId>
        <scope>runtime</scope>                            <!-- ### 追加箇所 ### -->
    </dependency>


[Step 9] Mavenセントラルリポジトリから取得するOracle JDBCドライバのグループIDを変更
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Mavenセントラルリポジトリで公開されているOracle提供ライブラリのグループ体系が再整理され、 JDBCドライバのグループIDが変更されました。
旧グループIDで提供された既存のドライバは継続して提供されますが、新規のドライバは新グループIDで提供されることになります。

これに伴い、ブランクプロジェクトにデフォルトで定義しているOracle JDBCドライバへの依存関係を修正しました。

**[手順が必要なケース]**

この手順は任意ですが、新グループIDで提供されているバージョンのドライバを利用する場合は修正することを推奨します。

**[修正方法]**

Oracle JDBCドライバのグループIDを変更します。

* pom.xml

.. code-block:: xml

    <dependency>
        <groupId>com.oracle.database.jdbc</groupId>      <!-- ### 変更箇所 ### -->
        <artifactId>ojdbc8</artifactId>
        <version>${ojdbc.version}</version>
        <scope>runtime</scope>
    </dependency>


[Step 10] Spring 5.3からSpring MVCのパスマッチングにおけるワイルドカードの記述方法が厳格化されたことへの対応
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Spring 5.3から、Spring MVCのパスマッチングを効率化するため、従来の `AntPathMatcher` の代わりに `PathPatternParser` を利用するよう変更されました。

`PathPatternParser` では配下全体を示すワイルドカード `**` の扱いが厳格化されており、`**` をパスパターンの途中（末尾以外）に含めることができません。このため、従来は問題なかったパスパターンが原因でアプリケーションの起動やリクエスト処理に失敗する可能性があります。

**[手順が必要なケース]**

以下のケースに当てはまる場合、修正を行ってください。

* `HandlerInterceptor` 等の適用において、パスパターンの途中（末尾以外）に `**` を記述している

**[修正方法]**

実現していた要件に応じて、以下のいずれかの変更を加えてください。

* パスパターンの途中（末尾以外）の `**` を `*` に変更する
* パスパターンの途中（末尾以外）の `**` より後のパターンを削除する

以下に `**` を `*` に変更する例を示します。

* spring-mvc.xml

.. code-block:: xml

    <mvc:interceptor>
        <mvc:mapping path="/**" />
        <mvc:exclude-mapping path="/resources/**" />
        <mvc:exclude-mapping path="/sample/**/use-case/**" />      <!-- ### 変更箇所(変更前) ### -->
        <mvc:exclude-mapping path="/sample/*/use-case/**" />       <!-- ### 変更箇所(変更後) ### -->
        <bean
            class="org.terasoluna.gfw.web.logging.TraceLoggingInterceptor" />
    </mvc:interceptor>


[Step 11] Spring 5.3から `@PathVariable` における拡張子の扱いが変更されたことへの対応
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Spring MVCのリクエストマッピングにおいて、従来は拡張子を利用してコンテンツタイプごとにハンドラメソッドを切り替えることができました。

現在は `Accept` ヘッダでコンテンツタイプを指定するのが主流となったため、
Spring 5.2.4からリクエストマッピングに拡張子を使うことが非推奨となり、Spring 5.3.0からデフォルト設定で拡張子による切り替えが無効になりました。

この影響により、 従来は拡張子が `@PathVariable` でバインドされる値に含まれませんでしたが、含まれるようになりました。

**[手順が必要なケース]**

以下のケースに当てはまる場合、修正を行ってください。

* `@RequestMapping` のパス末尾を変数としており、 `@PathVariable` でバインドしている

**[修正方法]**

パス変数をバインドするハンドラメソッドでは、拡張子の有無を判定して適切に処理するよう修正してください。

従来のように `@PathVariable` でバインドされる値に拡張子が含まれないよう変更したい場合は、以下のいずれかの修正を行ないます。

* `mvc:annotation-driven` の設定で `suffix-pattern` を有効にする（全体）
* `@RequestMapping` で拡張子無しと有りの両方のパスにマッピングする（個別）

詳細は、開発ガイドラインの \ `3.4.1.4.2. URLのパスから値を取得する <http://terasolunaorg.github.io/guideline/5.7.0.RELEASE/ja/ImplementationAtEachLayer/ApplicationLayer.html#controller-method-argument-pathvariable-label>`_\ の
Warning「Spring Framework 5.3.0より、パスの最後をパス変数にする場合、バインドされる値に拡張子が含まれるように変更された。」を参照してください。


[Step 12] Spring 5.3から非推奨となったAPIへの対応
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Spring 5.3からいくつかのAPIが非推奨となりました。本フレームワークで利用するものは以下の通りです。

* Spring WebMVC : `HandlerInterceptorAdapter` インタフェース
* Spring Core : `StringUtils#isEmpty` メソッド
* Spring JDBC : `JdbcTemplate#queryForObject` 等のうち、SQLパラメータを `Object[]` 引数で取っているメソッドの一部

Spring 5.3.3の非推奨APIについては、以下を参照してください。

* \ `Spring 5.3.3のDeprecated API <https://docs.spring.io/spring-framework/docs/5.3.3/javadoc-api/deprecated-list.html>`_\

**[手順が必要なケース]**

以下のケースに当てはまる場合、必要に応じて修正を行ってください。

* 上記の非推奨APIを利用している

**[修正方法]**

Javadocを参考に、非推奨APIを代替APIに置き換えてください。

* \ `HandlerInterceptorAdapter インタフェース <https://docs.spring.io/spring-framework/docs/5.3.3/javadoc-api/org/springframework/web/servlet/handler/HandlerInterceptorAdapter.html>`_\
* \ `StringUtils#isEmpty メソッド <https://docs.spring.io/spring-framework/docs/5.3.3/javadoc-api/org/springframework/util/StringUtils.html#isEmpty-java.lang.Object->`_\
* \ `JdbcTemplate#queryForObject メソッド <https://docs.spring.io/spring-framework/docs/5.3.3/javadoc-api/org/springframework/jdbc/core/JdbcOperations.html#queryForObject-java.lang.String-java.lang.Object:A-org.springframework.jdbc.core.RowMapper->`_\ （一例）


[Step 13] Spring Security OAuth 2.5から `DefaultUserAuthenticationConverter#getAuthorities` の可視性が変更されたことへの対応
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

\ `9.9.3.2.3. リソースサーバへの独自項目連携方法 <http://terasolunaorg.github.io/guideline/5.6.1.RELEASE/ja/Security/OAuth.html#oauthauthorizationserverhowtogetotherthanusername>`_\ のリソースサーバの実装において、
認可サーバから連携された情報を `@AuthenticationPrincipal` 引数で取得するために `DefaultUserAuthenticationConverter` を拡張しています。

Spring Security OAuth 2.5から、拡張を容易にするため `DefaultUserAuthenticationConverter#getAuthorities` メソッドの可視性が変更されました。
これにより、5.6.1まで開発ガイドラインで解説していた実装を変更する必要が生じます。

**[手順が必要なケース]**

以下のケースに当てはまる場合、修正を行ってください。

* 開発ガイドラインに準拠して、リソースサーバへの独自項目連携の実装を行なっている

**[修正方法]**

開発ガイドラインを参考にして、修正を行ってください。

* \ `変更前（5.6.1） <http://terasolunaorg.github.io/guideline/5.6.1.RELEASE/ja/Security/OAuth.html#id84>`_\
* \ `変更後（5.7.0） <http://terasolunaorg.github.io/guideline/5.7.0.RELEASE/ja/Security/OAuth.html#id84>`_\


[Step 14] JUnit 4.13から非推奨となったAPIへの対応
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

JUnit 4.13からいくつかのAPIが非推奨となりました。本フレームワークで利用するものは以下の通りです。

* `Assert#assertThat` メソッド

JUnit 4.13.1の非推奨APIについては、以下を参照してください。

* \ `JUnit 4.13.1のDeprecated API <https://junit.org/junit4/javadoc/4.13.1/deprecated-list.html>`_\

**[手順が必要なケース]**

以下のケースに当てはまる場合、必要に応じて修正を行ってください。

* 上記の非推奨APIを利用している

**[修正方法]**

Javadocを参考に、非推奨APIを代替APIに置き換えてください。

* \ `Assert#assertThat メソッド <https://junit.org/junit4/javadoc/4.13.1/org/junit/Assert.html#assertThat(T,%20org.hamcrest.Matcher)>`_\


5.7.0用のAppendix
--------------------------------------------------------------------------------

.. _Eclipse_WTP_Project_5.7.0:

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
`Eclipse WTP Project of 5.7.0.RELEASE <https://github.com/terasolunaorg/terasoluna-gfw-web-blank/releases/tag/5.7.0.RELEASE>`_ をダウンロードしてください。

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
      - terasoluna-gfw-common-5.5.1.RELEASE.jar
      - terasoluna-gfw-common-5.6.0.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - terasoluna-gfw-jodatime-5.5.1.RELEASE.jar
      - terasoluna-gfw-jodatime-5.6.0.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - terasoluna-gfw-security-web-5.5.1.RELEASE.jar
      - terasoluna-gfw-security-web-5.6.0.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - terasoluna-gfw-web-5.5.1.RELEASE.jar
      - terasoluna-gfw-web-5.6.0.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - terasoluna-gfw-web-jsp-5.5.1.RELEASE.jar
      - terasoluna-gfw-web-jsp-5.6.0.RELEASE.jar
      - \*
      - \*
      - \*
    * - Spring Framework
      - spring-aop-5.1.4.RELEASE.jar
      - spring-aop-5.2.3.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-aspects-5.1.4.RELEASE.jar
      - spring-aspects-5.2.3.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-beans-5.1.4.RELEASE.jar
      - spring-beans-5.2.3.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-context-5.1.4.RELEASE.jar
      - spring-context-5.2.3.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-context-support-5.1.4.RELEASE.jar
      - spring-context-support-5.2.3.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-core-5.1.4.RELEASE.jar
      - spring-core-5.2.3.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-expression-5.1.4.RELEASE.jar
      - spring-expression-5.2.3.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-jcl-5.1.4.RELEASE.jar
      - spring-jcl-5.2.3.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-jdbc-5.1.4.RELEASE.jar
      - spring-jdbc-5.2.3.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-orm-5.1.4.RELEASE.jar
      - spring-orm-5.2.3.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-tx-5.1.4.RELEASE.jar
      - spring-tx-5.2.3.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-web-5.1.4.RELEASE.jar
      - spring-web-5.2.3.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-webmvc-5.1.4.RELEASE.jar
      - spring-webmvc-5.2.3.RELEASE.jar
      - \*
      - \*
      - \*
    * - Spring Data Commons
      - spring-data-commons-2.1.4.RELEASE.jar
      - spring-data-commons-2.2.4.RELEASE.jar
      - \*
      - \*
      - \*
    * - Spring Data JPA
      - spring-data-jpa-2.1.4.RELEASE.jar
      - spring-data-jpa-2.2.4.RELEASE.jar
      - \
      - \
      - \*
    * - Spring Security
      - spring-security-acl-5.1.3.RELEASE.jar
      - spring-security-acl-5.2.1.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-security-config-5.1.3.RELEASE.jar
      - spring-security-config-5.2.1.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-security-core-5.1.3.RELEASE.jar
      - spring-security-core-5.2.1.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-security-taglibs-5.1.3.RELEASE.jar
      - spring-security-taglibs-5.2.1.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-security-web-5.1.3.RELEASE.jar
      - spring-security-web-5.2.1.RELEASE.jar
      - \*
      - \*
      - \*
    * - MyBatis3
      - mybatis-3.5.0.jar
      - mybatis-3.5.3.jar
      - \
      - \*
      - \
    * - MyBatis Spring
      - mybatis-spring-2.0.0.jar
      - mybatis-spring-2.0.3.jar
      - \
      - \*
      - \
    * - Hibernate ORM
      - hibernate-commons-annotations-5.0.4.Final.jar
      - hibernate-commons-annotations-5.1.0.Final.jar
      - \
      - \
      - \*
    * - 
      - hibernate-core-5.3.7.Final.jar
      - hibernate-core-5.4.10.Final.jar
      - \
      - \
      - \*
    * - 
      - hibernate-entitymanager-5.3.7.Final.jar
      - hibernate-entitymanager-5.4.10.Final.jar
      - \
      - \
      - \*
    * - H2 Database Engine
      - \-
      - h2-1.4.200.jar
      - \
      - \*
      - \*
    * - 
      - jandex-2.0.5.Final.jar
      - jandex-2.1.1.Final.jar
      - \
      - \
      - \*
    * - 
      - javassist-3.23.1-GA.jar
      - javassist-3.24.0-GA.jar
      - \
      - \
      - \*
    * - AspectJ
      - aspectjrt-1.9.2.jar
      - aspectjrt-1.9.5.jar
      - \*
      - \*
      - \*
    * - 
      - aspectjweaver-1.9.2.jar
      - aspectjweaver-1.9.5.jar
      - \*
      - \*
      - \*
    * - Log4Jdbc Remix
      - log4jdbc-remix-0.2.7.jar
      - \-
      - \*
      - \*
      - \*
    * - SLF4J
      - slf4j-api-1.7.25.jar
      - slf4j-api-1.7.30.jar
      - \*
      - \*
      - \*
    * - 
      - jcl-over-slf4j-1.7.25.jar
      - jcl-over-slf4j-1.7.30.jar
      - \*
      - \*
      - \*
    * - Jackson
      - jackson-annotations-2.9.0.jar
      - jackson-annotations-2.10.2.jar
      - \*
      - \*
      - \*
    * - 
      - jackson-core-2.9.8.jar
      - jackson-core-2.10.2.jar
      - \*
      - \*
      - \*
    * - 
      - jackson-databind-2.9.8.jar
      - jackson-databind-2.10.2.jar
      - \*
      - \*
      - \*
    * - 
      - jackson-datatype-joda-2.9.8.jar
      - jackson-datatype-joda-2.10.2.jar
      - \*
      - \*
      - \*
    * - 
      - jackson-datatype-jsr310-2.9.8.jar
      - jackson-datatype-jsr310-2.10.2.jar
      - \*
      - \*
      - \*
    * - 
      - classmate-1.4.0.jar
      - classmate-1.5.1.jar
      - \*
      - \*
      - \*
    * - Hibernate Validator
      - hibernate-validator-6.0.14.Final.jar
      - hibernate-validator-6.0.18.Final.jar
      - \*
      - \*
      - \*
    * - Dozer
      - dozer-core-6.4.1.jar
      - dozer-core-6.5.0.jar
      - \*
      - \*
      - \*
    * - 
      - dozer-spring4-6.4.1.jar
      - dozer-spring4-6.5.0.jar
      - \*
      - \*
      - \*
    * - Jboss Logging
      - jboss-logging-3.3.2.Final.jar
      - jboss-logging-3.4.1.Final.jar
      - \*
      - \*
      - \*
    * - 
      - commons-dbcp2-2.5.0.jar
      - commons-dbcp2-2.7.0.jar
      - \*
      - \*
      - \*
    * - 
      - commons-lang3-3.8.1.jar
      - commons-lang3-3.9.jar
      - \*
      - \*
      - \*
    * - 
      - commons-pool2-2.6.0.jar
      - commons-pool2-2.7.0.jar
      - \*
      - \*
      - \*
    * - Apache Commons BeanUtils
      - commons-beanutils-1.9.3.jar
      - commons-beanutils-1.9.4.jar
      - \*
      - \*
      - \*
    * - Joda Time
      - joda-time-2.10.1.jar
      - joda-time-2.10.5.jar
      - \*
      - \*
      - \*
    * - Tomcat
      - tomcat-el-api-9.0.10.jar
      - \-
      - \*
      - \*
      - \*
    * - 
      - tomcat-jsp-api-9.0.10.jar
      - \-
      - \*
      - \*
      - \*
    * - 
      - tomcat-servlet-api-9.0.10.jar
      - \-
      - \*
      - \*
      - \*
    * - Byte Buddy
      - byte-buddy-1.9.7.jar
      - byte-buddy-1.10.6.jar
      - \
      - \
      - \*
    * - Javax
      - javax.activation-api-1.2.0.jar
      - \-
      - \*
      - \*
      - \*
    * - Jakarta
      - \-
      - jakarta.activation-api-1.2.1.jar
      - \
      - \
      - \*
    * - 
      - \-
      - jakarta.xml.bind-api-2.3.2.jar
      - \
      - \
      - \*
    * - TXW2 Runtime
      - \-
      - txw2-2.3.2.jar
      - \
      - \
      - \*
    * - JAXB
      - jaxb-api-2.3.1.jar
      - \-
      - \*
      - \*
      - \*
    * - 
      - \-
      - jaxb-runtime-2.3.2.jar
      - \
      - \
      - \*
    * - FastInfoset
      - \-
      - FastInfoset-1.2.16.jar
      - \
      - \
      - \*
    * - Extended StAX API
      - \-
      - stax-ex-1.8.1.jar
      - \
      - \
      - \*
    * - Istack Common Utility Code Runtime
      - \-
      - istack-commons-runtime-3.0.8.jar
      - \
      - \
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
      - spring-test-5.1.4.RELEASE.jar
      - spring-test-5.2.3.RELEASE.jar
      - \*
      - \*
      - \*
    * - Apache Commons Codec
      - commons-codec-1.11.jar
      - \-
      - \*
      - \*
      - \*
    * - Tomcat
      - \-
      - tomcat-el-api-9.0.30.jar
      - \*
      - \*
      - \*
    * - 
      - \-
      - tomcat-jsp-api-9.0.30.jar
      - \*
      - \*
      - \*
    * - 
      - \-
      - tomcat-servlet-api-9.0.30.jar
      - \*
      - \*
      - \*
    * - Tomcat Embed El
      - tomcat-embed-el-9.0.10.jar
      - tomcat-embed-el-9.0.30.jar
      - \*
      - \*
      - \*
    * - Mockito Core
      - mockito-core-2.23.4.jar
      - mockito-core-3.1.0.jar
      - \*
      - \*
      - \*
    * - Byte Buddy
      - byte-buddy-1.9.7.jar
      - byte-buddy-1.10.6.jar
      - \*
      - \*
      - \
    * - 
      - byte-buddy-agent-1.9.7.jar
      - byte-buddy-agent-1.10.6.jar
      - \*
      - \*
      - \*
    * - Hamcrest
      - \-
      - hamcrest-2.1.jar
      - \*
      - \*
      - \*
    * - 
      - hamcrest-core-1.3.jar
      - hamcrest-core-2.1.jar
      - \*
      - \*
      - \*
    * - 
      - hamcrest-library-1.3.jar
      - \-
      - \*
      - \*
      - \*
    * - Apache HTTPClient
      - httpclient-4.5.6.jar
      - \-
      - \*
      - \*
      - \*
    * - 
      - httpcore-4.4.10.jar
      - \-
      - \*
      - \*
      - \*
    * - Selenium
      - selenium-api-3.14.0.jar
      - selenium-api-3.141.59.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-chrome-driver-3.14.0.jar
      - selenium-chrome-driver-3.141.59.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-edge-driver-3.14.0.jar
      - selenium-edge-driver-3.141.59.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-firefox-driver-3.14.0.jar
      - selenium-firefox-driver-3.141.59.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-ie-driver-3.14.0.jar
      - selenium-ie-driver-3.141.59.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-java-3.14.0.jar
      - selenium-java-3.141.59.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-opera-driver-3.14.0.jar
      - selenium-opera-driver-3.141.59.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-remote-driver-3.14.0.jar
      - selenium-remote-driver-3.141.59.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-safari-driver-3.14.0.jar
      - selenium-safari-driver-3.141.59.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-support-3.14.0.jar
      - selenium-support-3.141.59.jar
      - \*
      - \*
      - \*
    * - Squareup
      - okhttp-3.10.0.jar
      - okhttp-3.14.6.jar
      - \*
      - \*
      - \*
    * - 
      - okio-1.14.1.jar
      - okio-1.14.0.jar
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
      - terasoluna-gfw-common-5.5.1.RELEASE-sources.jar
      - terasoluna-gfw-common-5.6.0.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - terasoluna-gfw-jodatime-5.5.1.RELEASE-sources.jar
      - terasoluna-gfw-jodatime-5.6.0.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - terasoluna-gfw-security-web-5.5.1.RELEASE-sources.jar
      - terasoluna-gfw-security-web-5.6.0.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - terasoluna-gfw-web-5.5.1.RELEASE-sources.jar
      - terasoluna-gfw-web-5.6.0.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - terasoluna-gfw-web-jsp-5.5.1.RELEASE-sources.jar
      - terasoluna-gfw-web-jsp-5.6.0.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - Spring Framework
      - spring-aop-5.1.4.RELEASE-sources.jar
      - spring-aop-5.2.3.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-aspects-5.1.4.RELEASE-sources.jar
      - spring-aspects-5.2.3.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-beans-5.1.4.RELEASE-sources.jar
      - spring-beans-5.2.3.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-context-5.1.4.RELEASE-sources.jar
      - spring-context-5.2.3.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-context-support-5.1.4.RELEASE-sources.jar
      - spring-context-support-5.2.3.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-core-5.1.4.RELEASE-sources.jar
      - spring-core-5.2.3.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-expression-5.1.4.RELEASE-sources.jar
      - spring-expression-5.2.3.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-jcl-5.1.4.RELEASE-sources.jar
      - spring-jcl-5.2.3.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-jdbc-5.1.4.RELEASE-sources.jar
      - spring-jdbc-5.2.3.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-orm-5.1.4.RELEASE-sources.jar
      - spring-orm-5.2.3.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-tx-5.1.4.RELEASE-sources.jar
      - spring-tx-5.2.3.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-web-5.1.4.RELEASE-sources.jar
      - spring-web-5.2.3.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-webmvc-5.1.4.RELEASE-sources.jar
      - spring-webmvc-5.2.3.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - Spring Data Commons
      - spring-data-commons-2.1.4.RELEASE-sources.jar
      - spring-data-commons-2.2.4.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - Spring Data JPA
      - spring-data-jpa-2.1.4.RELEASE-sources.jar
      - spring-data-jpa-2.2.4.RELEASE-sources.jar
      - \
      - \
      - \*
    * - Spring Security
      - spring-security-acl-5.1.3.RELEASE-sources.jar
      - spring-security-acl-5.2.1.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-security-config-5.1.3.RELEASE-sources.jar
      - spring-security-config-5.2.1.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-security-core-5.1.3.RELEASE-sources.jar
      - spring-security-core-5.2.1.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-security-taglibs-5.1.3.RELEASE-sources.jar
      - spring-security-taglibs-5.2.1.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-security-web-5.1.3.RELEASE-sources.jar
      - spring-security-web-5.2.1.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - MyBatis3
      - mybatis-3.5.0-sources.jar
      - mybatis-3.5.3-sources.jar
      - \
      - \*
      - \
    * - MyBatis Spring
      - mybatis-spring-2.0.0-sources.jar
      - mybatis-spring-2.0.3-sources.jar
      - \
      - \*
      - \
    * - Hibernate ORM
      - hibernate-commons-annotations-5.0.4.Final-sources.jar
      - hibernate-commons-annotations-5.1.0.Final-sources.jar
      - \
      - \
      - \*
    * - 
      - hibernate-core-5.3.7.Final-sources.jar
      - hibernate-core-5.4.10.Final-sources.jar
      - \
      - \
      - \*
    * - 
      - hibernate-entitymanager-5.3.7.Final-sources.jar
      - hibernate-entitymanager-5.4.10.Final-sources.jar
      - \
      - \
      - \*
    * - 
      - jandex-2.0.5.Final-sources.jar
      - jandex-2.1.1.Final-sources.jar
      - \
      - \
      - \*
    * - 
      - javassist-3.23.1-GA-sources.jar
      - javassist-3.24.0-GA-sources.jar
      - \
      - \
      - \*
    * - H2 Database Engine
      - h2-1.4.197-sources.jar
      - h2-1.4.200-sources.jar
      - \
      - \*
      - \*
    * - AspectJ
      - aspectjrt-1.9.2-sources.jar
      - aspectjrt-1.9.5-sources.jar
      - \*
      - \*
      - \*
    * - 
      - aspectjweaver-1.9.2-sources.jar
      - aspectjweaver-1.9.5-sources.jar
      - \*
      - \*
      - \*
    * - Log4Jdbc Remix
      - log4jdbc-remix-0.2.7-sources.jar
      - \-
      - \*
      - \*
      - \*
    * - SLF4J
      - slf4j-api-1.7.25-sources.jar
      - slf4j-api-1.7.30-sources.jar
      - \*
      - \*
      - \*
    * - 
      - jcl-over-slf4j-1.7.25-sources.jar
      - jcl-over-slf4j-1.7.30-sources.jar
      - \*
      - \*
      - \*
    * - Jackson
      - jackson-annotations-2.9.0-sources.jar
      - jackson-annotations-2.10.2-sources.jar
      - \*
      - \*
      - \*
    * - 
      - jackson-core-2.9.8-sources.jar
      - jackson-core-2.10.2-sources.jar
      - \*
      - \*
      - \*
    * - 
      - jackson-databind-2.9.8-sources.jar
      - jackson-databind-2.10.2-sources.jar
      - \*
      - \*
      - \*
    * - 
      - jackson-datatype-joda-2.9.8-sources.jar
      - jackson-datatype-joda-2.10.2-sources.jar
      - \*
      - \*
      - \*
    * - 
      - jackson-datatype-jsr310-2.9.8-sources.jar
      - jackson-datatype-jsr310-2.10.2-sources.jar
      - \*
      - \*
      - \*
    * - 
      - classmate-1.4.0-sources.jar
      - classmate-1.5.1-sources.jar
      - \*
      - \*
      - \*
    * - Hibernate Validator
      - hibernate-validator-6.0.14.Final-sources.jar
      - hibernate-validator-6.0.18.Final-sources.jar
      - \*
      - \*
      - \*
    * - Dozer
      - dozer-core-6.4.1-sources.jar
      - dozer-core-6.5.0-sources.jar
      - \*
      - \*
      - \*
    * - 
      - dozer-spring4-6.4.1-sources.jar
      - dozer-spring4-6.5.0-sources.jar
      - \*
      - \*
      - \*
    * - Jboss Logging
      - jboss-logging-3.3.2.Final-sources.jar
      - jboss-logging-3.4.1.Final-sources.jar
      - \*
      - \*
      - \*
    * - 
      - commons-dbcp2-2.5.0-sources.jar
      - commons-dbcp2-2.7.0-sources.jar
      - \*
      - \*
      - \*
    * - 
      - commons-lang3-3.8.1-sources.jar
      - commons-lang3-3.9-sources.jar
      - \*
      - \*
      - \*
    * - 
      - commons-pool2-2.6.0-sources.jar
      - commons-pool2-2.7.0-sources.jar
      - \*
      - \*
      - \*
    * - Apache Commons BeanUtils
      - commons-beanutils-1.9.3-sources.jar
      - commons-beanutils-1.9.4-sources.jar
      - \*
      - \*
      - \*
    * - Joda Time
      - joda-time-2.10.1-sources.jar
      - joda-time-2.10.5-sources.jar
      - \*
      - \*
      - \*
    * - Javax
      - javax.activation-api-1.2.0-sources.jar
      - \-
      - \*
      - \*
      - \*
    * - Jakarta
      - \-
      - jakarta.activation-api-1.2.1-sources.jar
      - \
      - \
      - \*
    * - 
      - \-
      - jakarta.xml.bind-api-2.3.2-sources.jar
      - \
      - \
      - \*
    * - TXW2 Runtime
      - \-
      - txw2-2.3.2-sources.jar
      - \
      - \
      - \*
    * - JAXB
      - jaxb-api-2.3.1-sources.jar
      - \-
      - \*
      - \*
      - \*
    * - 
      - \-
      - jaxb-runtime-2.3.2-sources.jar
      - \
      - \
      - \*
    * - FastInfoset
      - \-
      - FastInfoset-1.2.16-sources.jar
      - \
      - \
      - \*
    * - Extended StAX API
      - \-
      - stax-ex-1.8.1-sources.jar
      - \
      - \
      - \*
    * - Istack Common Utility Code Runtime
      - \-
      - istack-commons-runtime-3.0.8-sources.jar
      - \
      - \
      - \*
    * - Spring TestContext Framework
      - spring-test-5.1.4.RELEASE-sources.jar
      - spring-test-5.2.3.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - Apache Commons Codec
      - commons-codec-1.11-sources.jar
      - \-
      - \*
      - \*
      - \*
    * - Tomcat
      - tomcat-el-api-9.0.10-sources.jar
      - tomcat-el-api-9.0.30-sources.jar
      - \*
      - \*
      - \*
    * - 
      - tomcat-jsp-api-9.0.10-sources.jar
      - tomcat-jsp-api-9.0.30-sources.jar
      - \*
      - \*
      - \*
    * - 
      - tomcat-servlet-api-9.0.10-sources.jar
      - tomcat-servlet-api-9.0.30-sources.jar
      - \*
      - \*
      - \*
    * - Tomcat Embed El	
      - tomcat-embed-el-9.0.10-sources.jar
      - tomcat-embed-el-9.0.30-sources.jar
      - \*
      - \*
      - \*
    * - Mockito Core
      - mockito-core-2.23.4-sources.jar
      - mockito-core-3.1.0-sources.jar
      - \*
      - \*
      - \*
    * - Byte Buddy
      - byte-buddy-1.9.7-sources.jar
      - byte-buddy-1.10.6-sources.jar
      - \*
      - \*
      - \*
    * - 
      - byte-buddy-agent-1.9.7-sources.jar
      - byte-buddy-agent-1.10.6-sources.jar
      - \*
      - \*
      - \*
    * - Hamcrest
      - \-
      - hamcrest-2.1-sources.jar
      - \*
      - \*
      - \*
    * - 
      - hamcrest-core-1.3-sources.jar
      - hamcrest-core-2.1-sources.jar
      - \*
      - \*
      - \*
    * - 
      - hamcrest-library-1.3-sources.jar
      - \-
      - \*
      - \*
      - \*
    * - Apache HTTPClient
      - httpclient-4.5.6-sources.jar
      - \-
      - \*
      - \*
      - \*
    * - 
      - httpcore-4.4.10-sources.jar
      - \-
      - \*
      - \*
      - \*
    * - Selenium
      - selenium-api-3.14.0-sources.jar
      - selenium-api-3.141.59-sources.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-chrome-driver-3.14.0-sources.jar
      - selenium-chrome-driver-3.141.59-sources.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-edge-driver-3.14.0-sources.jar
      - selenium-edge-driver-3.141.59-sources.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-firefox-driver-3.14.0-sources.jar
      - selenium-firefox-driver-3.141.59-sources.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-ie-driver-3.14.0-sources.jar
      - selenium-ie-driver-3.141.59-sources.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-java-3.14.0-sources.jar
      - selenium-java-3.141.59-sources.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-opera-driver-3.14.0-sources.jar
      - selenium-opera-driver-3.141.59-sources.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-remote-driver-3.14.0-sources.jar
      - selenium-remote-driver-3.141.59-sources.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-safari-driver-3.14.0-sources.jar
      - selenium-safari-driver-3.141.59-sources.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-support-3.14.0-sources.jar
      - selenium-support-3.141.59-sources.jar
      - \*
      - \*
      - \*
    * - Squareup
      - okhttp-3.10.0-sources.jar
      - okhttp-3.14.6-sources.jar
      - \*
      - \*
      - \*
    * - 
      - okio-1.14.1-sources.jar
      - okio-1.14.0-sources.jar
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
      - terasoluna-gfw-common-5.5.1.RELEASE
      - terasoluna-gfw-common-5.6.0.RELEASE
      - \*
      - \*
      - \*
    * - 
      - terasoluna-gfw-jodatime-5.5.1.RELEASE
      - terasoluna-gfw-jodatime-5.6.0.RELEASE
      - \*
      - \*
      - \*
    * - 
      - terasoluna-gfw-security-web-5.5.1.RELEASE
      - terasoluna-gfw-security-web-5.6.0.RELEASE
      - \*
      - \*
      - \*
    * - 
      - terasoluna-gfw-web-5.5.1.RELEASE
      - terasoluna-gfw-web-5.6.0.RELEASE
      - \*
      - \*
      - \*
    * - 
      - terasoluna-gfw-web-jsp-5.5.1.RELEASE
      - terasoluna-gfw-web-jsp-5.6.0.RELEASE
      - \*
      - \*
      - \*
    * - Spring Framework
      - spring-aop-5.1.4.RELEASE
      - spring-aop-5.2.3.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-aspects-5.1.4.RELEASE
      - spring-aspects-5.2.3.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-beans-5.1.4.RELEASE
      - spring-beans-5.2.3.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-context-5.1.4.RELEASE
      - spring-context-5.2.3.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-context-support-5.1.4.RELEASE
      - spring-context-support-5.2.3.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-core-5.1.4.RELEASE
      - spring-core-5.2.3.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-expression-5.1.4.RELEASE
      - spring-expression-5.2.3.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-jcl-5.1.4.RELEASE
      - spring-jcl-5.2.3.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-jdbc-5.1.4.RELEASE
      - spring-jdbc-5.2.3.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-orm-5.1.4.RELEASE
      - spring-orm-5.2.3.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-tx-5.1.4.RELEASE
      - spring-tx-5.2.3.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-web-5.1.4.RELEASE
      - spring-web-5.2.3.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-webmvc-5.1.4.RELEASE
      - spring-webmvc-5.2.3.RELEASE
      - \*
      - \*
      - \*
    * - Spring Data Commons
      - spring-data-commons-2.1.4.RELEASE
      - spring-data-commons-2.2.4.RELEASE
      - \*
      - \*
      - \*
    * - Spring Data JPA
      - spring-data-jpa-2.1.4.RELEASE
      - spring-data-jpa-2.2.4.RELEASE
      - \
      - \
      - \*
    * - Spring Security
      - spring-security-acl-5.1.3.RELEASE
      - spring-security-acl-5.2.1.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-security-config-5.1.3.RELEASE
      - spring-security-config-5.2.1.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-security-core-5.1.3.RELEASE
      - spring-security-core-5.2.1.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-security-taglibs-5.1.3.RELEASE
      - spring-security-taglibs-5.2.1.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-security-web-5.1.3.RELEASE
      - spring-security-web-5.2.1.RELEASE
      - \*
      - \*
      - \*
    * - MyBatis3
      - mybatis-3.5.0
      - mybatis-3.5.3
      - \
      - \*
      - \
    * - MyBatis Spring
      - mybatis-spring-2.0.0
      - mybatis-spring-2.0.3
      - \
      - \*
      - \
    * - Hibernate ORM
      - hibernate-commons-annotations-5.0.4.Final
      - hibernate-commons-annotations-5.1.0.Final
      - \
      - \
      - \*
    * - 
      - hibernate-core-5.3.7.Final
      - hibernate-core-5.4.10.Final
      - \
      - \
      - \*
    * - 
      - hibernate-entitymanager-5.3.7.Final
      - hibernate-entitymanager-5.4.10.Final
      - \
      - \
      - \*
    * - 
      - jandex-2.0.5.Final
      - jandex-2.1.1.Final
      - \
      - \
      - \*
    * - 
      - javassist-3.23.1-GA
      - javassist-3.24.0-GA
      - \
      - \
      - \*
    * - AspectJ
      - aspectjrt-1.9.2
      - aspectjrt-1.9.5
      - \*
      - \*
      - \*
    * - 
      - aspectjweaver-1.9.2
      - aspectjweaver-1.9.5
      - \*
      - \*
      - \*
    * - SLF4J
      - slf4j-api-1.7.25
      - slf4j-api-1.7.30
      - \*
      - \*
      - \*
    * - 
      - jcl-over-slf4j-1.7.25
      - jcl-over-slf4j-1.7.30
      - \*
      - \*
      - \*
    * - Jackson
      - jackson-annotations-2.9.0
      - jackson-annotations-2.10.2
      - \*
      - \*
      - \*
    * - 
      - jackson-core-2.9.8
      - jackson-core-2.10.2
      - \*
      - \*
      - \*
    * - 
      - jackson-databind-2.9.8
      - jackson-databind-2.10.2
      - \*
      - \*
      - \*
    * - 
      - jackson-datatype-joda-2.9.8
      - jackson-datatype-joda-2.10.2
      - \*
      - \*
      - \*
    * - 
      - jackson-datatype-jsr310-2.9.8
      - jackson-datatype-jsr310-2.10.2
      - \*
      - \*
      - \*
    * - 
      - classmate-1.4.0
      - classmate-1.5.1
      - \*
      - \*
      - \*
    * - Hibernate Validator
      - hibernate-validator-6.0.14.Final
      - hibernate-validator-6.0.18.Final
      - \*
      - \*
      - \*
    * - Dozer
      - dozer-core-6.4.1
      - dozer-core-6.5.0
      - \*
      - \*
      - \*
    * - 
      - dozer-spring4-6.4.1
      - dozer-spring4-6.5.0
      - \*
      - \*
      - \*
    * - Jboss Logging
      - jboss-logging-3.3.2.Final
      - jboss-logging-3.4.1.Final
      - \*
      - \*
      - \*
    * - 
      - commons-dbcp2-2.5.0
      - commons-dbcp2-2.7.0
      - \*
      - \*
      - \*
    * - 
      - commons-lang3-3.8.1
      - commons-lang3-3.9
      - \*
      - \*
      - \*
    * - 
      - commons-pool2-2.6.0
      - commons-pool2-2.7.0
      - \*
      - \*
      - \*
    * - Apache Commons BeanUtils
      - commons-beanutils-1.9.3
      - commons-beanutils-1.9.4
      - \*
      - \*
      - \*
    * - Joda Time
      - joda-time-2.10.1
      - joda-time-2.10.5
      - \*
      - \*
      - \*
    * - Spring TestContext Framework
      - spring-test-5.1.4.RELEASE
      - spring-test-5.2.3.RELEASE
      - \*
      - \*
      - \*
    * - Tomcat Embed El
      - tomcat-embed-el-9.0.10
      - tomcat-embed-el-9.0.30
      - \*
      - \*
      - \*
    * - Mockito Core
      - mockito-core-2.23.4
      - mockito-core-3.1.0
      - \*
      - \*
      - \*
    * - Byte Buddy
      - byte-buddy-1.9.7
      - byte-buddy-1.10.6
      - \*
      - \*
      - \*
    * - 
      - byte-buddy-agent-1.9.7
      - byte-buddy-agent-1.10.6
      - \*
      - \*
      - \*
    * - Hamcrest
      - hamcrest-core-1.3
      - hamcrest-core-2.1
      - \*
      - \*
      - \*
    * - Selenium
      - selenium-api-3.14.0
      - selenium-api-3.141.59
      - \*
      - \*
      - \*
    * - 
      - selenium-chrome-driver-3.14.0
      - selenium-chrome-driver-3.141.59
      - \*
      - \*
      - \*
    * - 
      - selenium-edge-driver-3.14.0
      - selenium-edge-driver-3.141.59
      - \*
      - \*
      - \*
    * - 
      - selenium-firefox-driver-3.14.0
      - selenium-firefox-driver-3.141.59
      - \*
      - \*
      - \*
    * - 
      - selenium-ie-driver-3.14.0
      - selenium-ie-driver-3.141.59
      - \*
      - \*
      - \*
    * - 
      - selenium-java-3.14.0
      - selenium-java-3.141.59
      - \*
      - \*
      - \*
    * - 
      - selenium-opera-driver-3.14.0
      - selenium-opera-driver-3.141.59
      - \*
      - \*
      - \*
    * - 
      - selenium-remote-driver-3.14.0
      - selenium-remote-driver-3.141.59
      - \*
      - \*
      - \*
    * - 
      - selenium-safari-driver-3.14.0
      - selenium-safari-driver-3.141.59
      - \*
      - \*
      - \*
    * - 
      - selenium-support-3.14.0
      - selenium-support-3.141.59
      - \*
      - \*
      - \*
    * - Squareup
      - okhttp-3.10.0
      - okhttp-3.14.6
      - \*
      - \*
      - \*
    * - 
      - okio-1.14.1
      - okio-1.14.0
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
    * - Log4Jdbc Remix
      - log4jdbc-remix-0.2.7
      - \*
      - \*
      - \*
    * - Javax
      - javax.activation-api-1.2.0
      - \*
      - \*
      - \*
    * - JAXB
      - jaxb-api-2.3.1
      - \*
      - \*
      - \*
    * - Tomcat
      - tomcat-el-api-9.0.10
      - \*
      - \*
      - \*
    * - 
      - tomcat-jsp-api-9.0.10
      - \*
      - \*
      - \*
    * - 
      - tomcat-servlet-api-9.0.10
      - \*
      - \*
      - \*
    * - Apache Commons Codec
      - commons-codec-1.11
      - \*
      - \*
      - \*
    * - H2 Database Engine
      - h2-1.4.197
      - \
      - \*
      - \*
    * - Hamcrest
      - hamcrest-library-1.3
      - \*
      - \*
      - \*
    * - Apache HTTPClient
      - httpclient-4.5.6
      - \*
      - \*
      - \*
    * - 
      - httpcore-4.4.10
      - \*
      - \*
      - \*

**[修正方法]**

``.classpath``

.. code-block:: xml

    <!-- ### 以下のクラスパスエントリーの削除が必要 ### -->

    <!-- omitted -->

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/log4jdbc-remix-0.2.7.jar"
        sourcepath="libsrc/log4jdbc-remix-0.2.7-sources.jar" />

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/javax.activation-api-1.2.0.jar"
        sourcepath="libsrc/javax.activation-api-1.2.0-sources.jar" />

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/jaxb-api-2.3.1.jar"
        sourcepath="libsrc/jaxb-api-2.3.1-sources.jar" />

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/tomcat-el-api-9.0.10.jar"
        sourcepath="libsrc/tomcat-el-api-9.0.10-sources.jar" />

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/tomcat-jsp-api-9.0.10.jar"
        sourcepath="libsrc/tomcat-jsp-api-9.0.10-sources.jar" />

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/tomcat-servlet-api-9.0.10.jar"
        sourcepath="libsrc/tomcat-servlet-api-9.0.10-sources.jar" />

    <classpathentry kind="lib"
        path="testlib/commons-codec-1.11.jar"
        sourcepath="libsrc/commons-codec-1.11-sources.jar" />

    <classpathentry kind="lib"
        path="testlib/h2-1.4.197.jar"
        sourcepath="libsrc/h2-1.4.197-sources.jar" />

    <classpathentry kind="lib"
        path="testlib/hamcrest-library-1.3.jar"
        sourcepath="libsrc/hamcrest-library-1.3-sources.jar" />

    <classpathentry kind="lib"
        path="testlib/httpclient-4.5.6.jar"
        sourcepath="libsrc/httpclient-4.5.6-sources.jar" />

    <classpathentry kind="lib"
        path="testlib/httpcore-4.4.10.jar"
        sourcepath="libsrc/httpcore-4.4.10-sources.jar" />

    <!-- omitted -->

``build.xml``

.. code-block:: xml

    <!-- ### 以下のクラスパスエントリーの削除が必要 ### -->

    <path id="build.classpath">
        <!-- omitted -->
        <pathelement location="${lib.dir}/log4jdbc-remix-0.2.7.jar"/>
        <pathelement location="${lib.dir}/javax.activation-api-1.2.0.jar"/>
        <pathelement location="${lib.dir}/jaxb-api-2.3.1.jar"/>
        <pathelement location="${lib.dir}/tomcat-el-api-9.0.10.jar"/>
        <pathelement location="${lib.dir}/tomcat-jsp-api-9.0.10.jar"/>
        <pathelement location="${lib.dir}/tomcat-servlet-api-9.0.10.jar"/>
        <!-- omitted -->
    </path>

    <path id="build.test.classpath">
        <!-- omitted -->
        <pathelement location="${testlib.dir}/commons-codec-1.11.jar"/>
        <pathelement location="${testlib.dir}/h2-1.4.197.jar"/>
        <pathelement location="${testlib.dir}/hamcrest-library-1.3.jar"/>
        <pathelement location="${testlib.dir}/httpclient-4.5.6.jar"/>
        <pathelement location="${testlib.dir}/httpcore-4.4.10.jar"/>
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
    * - H2 Database Engine
      - h2-1.4.200
      - \
      - \*
      - \*
    * - Jakarta
      - jakarta.activation-api-1.2.1
      - \
      - \
      - \*
    * - 
      - jakarta.xml.bind-api-2.3.2
      - \
      - \
      - \*
    * - Jaxb
      - jaxb-runtime-2.3.2
      - \
      - \
      - \*
    * - TXW2 Runtime
      - txw2-2.3.2
      - \
      - \
      - \*
    * - FastInfoset
      - FastInfoset-1.2.16
      - \
      - \
      - \*
    * - Extended StAX API
      - stax-ex-1.8.1
      - \
      - \
      - \*
    * - Istack Common Utility Code Runtime
      - istack-commons-runtime-3.0.8
      - \
      - \
      - \*
    * - Hamcrest
      - hamcrest-2.1
      - \*
      - \*
      - \*
    * - Tomcat
      - tomcat-el-api-9.0.30
      - \*
      - \*
      - \*
    * - 
      - tomcat-jsp-api-9.0.30
      - \*
      - \*
      - \*
    * - 
      - tomcat-servlet-api-9.0.30
      - \*
      - \*
      - \*


**[修正方法]**

``.classpath``

.. code-block:: xml

    <!-- ### 以下のクラスパスエントリーの追加が必要 ### -->

    <!-- omitted -->
    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/h2-1.4.200.jar"
        sourcepath="libsrc/h2-1.4.200-sources.jar" />

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/jakarta.activation-api-1.2.1.jar"
        sourcepath="libsrc/jakarta.activation-api-1.2.1-sources.jar" />

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/jakarta.xml.bind-api-2.3.2.jar"
        sourcepath="libsrc/jakarta.xml.bind-api-2.3.2-sources.jar" />

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/jaxb-runtime-2.3.2.jar"
        sourcepath="libsrc/jaxb-runtime-2.3.2-sources.jar" />

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/txw2-2.3.2.jar"
        sourcepath="libsrc/txw2-2.3.2-sources.jar" />

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/FastInfoset-1.2.16.jar"
        sourcepath="libsrc/FastInfoset-1.2.16-sources.jar" />

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/stax-ex-1.8.1.jar"
        sourcepath="libsrc/stax-ex-1.8.1-sources.jar" />

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/istack-commons-runtime-3.0.8.jar"
        sourcepath="libsrc/istack-commons-runtime-3.0.8-sources.jar" />

    <classpathentry kind="lib"
        path="testlib/hamcrest-2.1.jar"
        sourcepath="libsrc/hamcrest-2.1-sources.jar" />

    <classpathentry kind="lib"
        path="testlib/tomcat-el-api-9.0.30.jar"
        sourcepath="libsrc/tomcat-el-api-9.0.30-sources.jar" />

    <classpathentry kind="lib"
        path="testlib/tomcat-jsp-api-9.0.30.jar"
        sourcepath="libsrc/tomcat-jsp-api-9.0.30-sources.jar" />

    <classpathentry kind="lib"
        path="testlib/tomcat-servlet-api-9.0.30.jar"
        sourcepath="libsrc/tomcat-servlet-api-9.0.30-sources.jar" />

    <!-- omitted -->

``build.xml``

.. code-block:: xml

    <!-- ### 以下のクラスパスエントリーの追加が必要 ### -->

    <path id="build.classpath">
        <!-- omitted -->
        <pathelement location="${lib.dir}/h2-1.4.200.jar"/>
        <pathelement location="${lib.dir}/jakarta.activation-api-1.2.1.jar"/>
        <pathelement location="${lib.dir}/jakarta.xml.bind-api-2.3.2.jar"/>
        <pathelement location="${lib.dir}/jaxb-runtime-2.3.2.jar"/>
        <pathelement location="${lib.dir}/txw2-2.3.2.jar"/>
        <pathelement location="${lib.dir}/FastInfoset-1.2.16.jar"/>
        <pathelement location="${lib.dir}/stax-ex-1.8.1.jar"/>
        <pathelement location="${lib.dir}/istack-commons-runtime-3.0.8.jar"/>
        <!-- omitted -->
    </path>

    <path id="build.test.classpath">
        <!-- omitted -->
        <pathelement location="${testlib.dir}/hamcrest-2.1.jar"/>
        <pathelement location="${testlib.dir}/tomcat-el-api-9.0.30.jar"/>
        <pathelement location="${testlib.dir}/tomcat-jsp-api-9.0.30.jar"/>
        <pathelement location="${testlib.dir}/tomcat-servlet-api-9.0.30.jar"/>
        <!-- omitted -->
    </path>
