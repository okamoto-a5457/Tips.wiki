functions.phpに記述する方法と、CMS上で追加する方法がある
以下はfunctions.phpにて

```


/****************************************
        オプションページ追加
*****************************************/
// publish_posts - 投稿者権限
// edit_posts - 編集者権限
// manage_options - 管理者権限
    if( function_exists('acf_add_options_page') ) {
        acf_add_options_page(array(
            'page_title'     => '', // ページで表示されるタイトル
            'menu_title'    => '', // メニューで表示されるタイトル
            'menu_slug'     => 'company-general-settings', // 管理画面のメニュースラッグ
            'capability'    => 'publish_posts', // このメニューが表示されるユーザーの権限
            'redirect'    => false, // メニュークリック時、sub_pageにリダイレクトするか（デフォルトはtrue）
            'icon_url' => 'dashicons-edit-page',
        ));
        acf_add_options_sub_page(array( // 子ページ
            'page_title' 	=> '', // ページタイトル
            'menu_title'	=> '', // メニュータイトル
            'menu_slug' => 'company',
            'parent_slug'	=> 'company-general-settings', // 親メニューのスラッグ
            'capability'    => 'publish_posts', // このメニューが表示されるユーザーの権限
        ));
    }

    // 指定の投稿タイプのサブメニューとしてオプションページ追加
    function my_acf_add_options_page() {
        acf_add_options_sub_page(array(
            'page_title' => 'ページ編集',
            'menu_title' => 'ページ編集',
            'menu_slug' => 'related',
            'parent' => 'edit.php?post_type=school',
            'capability' => 'publish_posts'
        ));
        acf_add_options_sub_page(array(
            'page_title' => '求人一覧',
            'menu_title' => '求人一覧',
            'menu_slug' => 'recruitment_related',
            'parent' => 'edit.php?post_type=recruitment',
            'capability' => 'publish_posts'
        ));
        
        acf_add_options_sub_page(array(
            'page_title' => '',
            'menu_title' => '',
            'menu_slug' => 'base',
            'parent' => 'edit.php?post_type=recruitment',
            'capability' => 'manage_options'
        ));
    }
    add_action('acf/init', 'my_acf_add_options_page');


```