# How to lock blocks and templates

## 原文

[https://fullsiteediting.com/how-to-lock-blocks-and-templates/](https://fullsiteediting.com/how-to-lock-blocks-and-templates/)

## 意訳

このレッスンでは、ブロックロックとは何か、どのような場合にフルサイト編集に役立つのかを簡単に説明し、ブロックとテンプレートをロックするテクニックについて説明する。

### ブロックロックとは何か

ブロックロックの主な用途は、重要なブロックが誤って削除されるのを防ぐため、または特定のユーザーがブロックを削除できないようにするためです。

全ての WordPress コアブロックと実験的な Gutenberg ブロックをロックすることができます。ロックにはいくつかの種類があります。

- ブロック開発者は `templateLock` を使用してカスタムブロック内部ブロックをロックすることができる
- テーマおよびプラグイン開発者は、カスタム投稿タイプの登録またはフィルタリング時に、`template_lock` を使用してブロックテンプレートをロックできます。
- テーマ開発者は、ブロックマークアップの JSON コメントにお粗メータを追加することで、ブロックをロックすることができます。ブロックテンプレート、テンプレートパーツ、ブロックパターンをロックすることができます。
- ユーザーは権限に応じてエディターでブロックをロックしたりアンロックしたりできます。

このタイプのロックを使用すると、ユーザーが以下を行えないようにすることができます。

- ブロックを挿入する
- ブロックを削除する
- ドラッグ＆ドロップ、矢印キー、またはリストビューを使ってブロックを移動する
- テキストとメディア以外のものを編集する

また、ロック機能を使用して、再利用ブロックの編集を制限することもできます。

### エディターでブロックをロック、アンロックする方法

ロックされたブロックは、ツールバーやリストビューのアイコンで確認することができる。

![image](https://user-images.githubusercontent.com/28924629/222747635-480e22ed-1181-49c9-b5fd-4b4cc329c75b.png)

単一のブロックをロックするには、ブロックを選択し、ブロックツールバーの省略記号メニューからオプションモーダルを開きます。そして、ロックメニューを選択します。

![image](https://user-images.githubusercontent.com/28924629/222756452-3d915961-d7fe-46ab-a0fb-5773a1835481.png)

全てをロック、移動禁止、削除禁止から選択します。

![image](https://user-images.githubusercontent.com/28924629/222756514-5d00fd87-4d6d-425d-8aeb-4814088c1cb9.png)

グループ、カバー、カラムといったコンテナブロックの内側のブロックをロックすることができます。これら３つのブロックについては、ブロックモーダルの中に「内側の全てのブロックに適応」という４番目のオプションがあります。

![image](https://user-images.githubusercontent.com/28924629/222756550-2ce3fcdd-fc34-4377-b156-b3868420baed.png)

### テンプレートやブロックパターンで１つのブロックをロックする方法

テーマ開発者は、ブロックパターン、テンプレートパーツ、テンプレートで、コードでブロックをロックすることができます。

ブロックのコメントに追加する必要がある属性は、ロックと呼ばれます。そのオプションは以下の通り。

- move : ユーザーがブロックを移動できないようにする（ `true` or `false` ）
- remove : ユーザーがブロックを削除できないようにする（ `true` or `false` ）

```html
<!-- wp:heading {"lock":{"move":true,"remove":true}} -->
<h2>Heading two<br /></h2>
<!-- /wp:heading -->
```

### 複数のインナーブロックをロックする方法

内側のブロックをロックするには、テンプレートロックと呼ばれるものを使用する必要があります。

- `templateLock` とは、HTML テンプレートファイルやブロックパターンの内部で使用されます。
- `template_lock` は、カスタム投稿タイプのブロックテンプレートをロックしたいときに使用します。

テンプレートロックは、`true` や `false` の値を使用しません。その代わりに、オプションは以下の通りです。

- `all` : ユーザーが新しいブロックを挿入したり、ブロックを移動したり、削除したりできないようにします。
- `insert` : ユーザーがブロックを挿入または削除できないようにします。
- `contentOnly` : ユーザーがコンテンツ（テキストとメディア）を編集することのみを許可します

#### HTML ファイルやパターンの内部ブロックをロックする

テーマ開発者は、グループ、カバー、カラムブロックのブロック属性として `templateLock` を使用できます。これらは、サポートされている唯一のブロックです。

```html
<!-- wp:group {"templateLock":"all","lock":{"move":true,"remove":true}} -->
<div class="wp-block-group"></div>
<!-- /wp:group -->
```

#### カスタム投稿タイプのテンプレートをロックする

カスタム投稿タイプを登録する際に、ブロックテンプレートを登録する機能があります。このトピックについては、レッスン「[Creating templates for custom post type](https://fullsiteediting.com/lessons/creating-block-templates-for-custom-post-types/)」で詳しく説明しています。

`template_lock` は `register_post_type()` の引数です。

```php
function myplugin_register_book_post_type() {
  $args = array(
    'public' => true,
    'label'  => 'Books',
    'show_in_rest' => true,
    'template' => array(
      array( 'core/image', array(
        'align' => 'left',
      ) ),
      array( 'core/heading', array(
        'placeholder' => 'Add Author...',
      ) ),
      array( 'core/paragraph', array(
        'placeholder' => 'Add Description...',
        'lock' => array(
          'move'   => true,
          'remove' => true,
        ),
      ) ),
    ),
    template_lock => 'insert';
  );
  register_post_type( 'book', $args );
}
add_action( 'init', 'myplugin_register_book_post_type' );
```

**注意事項**
`lock` は１つのブロックをロックします。 `templateLock` は内側のブロックをロックします。

### ユーザーがブロックのロックを解除できないようにする方法

ブロックのロックとアンロックを行うユーザー、ユーザー権限もしくはケーパビリティを指定するには、 `block_editor_settings_all` フィルタを使用する必要があります。

このフィルタは、テーマの `functions.php` ファイルに追記することができます。

フィルタリングする設定は `canLockBlocks` と呼ばれ、`true` または `false` の値を受け取ります。

`true` は、ユーザーがブロックのロックとアンロックをできることを意味し、`false` はユーザーがロックとアンロックをできないことを意味します。デフォルトでは `true` です。

```php
add_filter(
	'block_editor_settings_all',
	static function( $settings, $context ) {
		// Allow for the Editor role and above.
		$settings['canLockBlocks'] = current_user_can( 'delete_others_posts' );

		// Only enable for specific user(s).
		$user = wp_get_current_user();
		if ( in_array( $user->user_email, array( 'user@example.com' ), true ) ) {
			$settings['canLockBlocks'] = false;
		}

		// Disable for posts/pages.
		if ( $context->post && $context->post->post_type === 'page' ) {
			$settings['canLockBlocks'] = false;
		}

		return $settings;
	},
	10,
	2
);
```
