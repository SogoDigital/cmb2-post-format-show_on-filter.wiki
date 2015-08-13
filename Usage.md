In order to use it, you need the "show_on" parameter like that:

     ` $cmb = new_cmb2_box( array(`
           `'id'            => 'test_metabox',`
           `'title'         => __('Article video', 'sage'),`
           `'object_types'  => array( 'post', ), // Post type`
           `'context'       => 'normal',`
           `'priority'      => 'high',`
           `'show_on'       => array( 'key' => 'post_format', 'value' => 'video' ),`
           `'show_names'    => true, // Show field names on the left`
           `//'cmb_styles'  => false, // false to disable the CMB stylesheet`
           `//'closed'      => true, // Keep the metabox closed by default`
       `) );`