A plugin is made in PHP. Begin with a comment formatted along these lines:


`/*`
`Plugin Name: SEO II Exercise`

`Plugin URI:  https://github.com/asathoor/SEO-II-exercise`

`Description: SEO enhancements to the theader`

`Version:     20170325`

`Author:      Per Thykjaer Jensen`

`Author URI:  http://multimusen.dk`

`License:     GPL2`

`License URI: https://www.gnu.org/licenses/gpl-2.0.html`

`Text Domain: petj-seo-ii`

`Domain Path: /languages`
`*/`


The functions can use a _hook_, like wp_head:


`add_action('wp_head','petj_seo_ii');`


wp_head will add content to the head section in header.php.

You can make your own hooks, like:

`add_action( string $tag, callable $function_to_add, int $priority = 10, int $accepted_args = 1 )`

for example in your plugin:

`add_action( 'name_of_action', 'your_function' );`

in the file and position where you want to use the function you'll have to add a do_action:

do_action( 'name_of_action' )

Read more here:

* [do_action](https://developer.wordpress.org/reference/functions/do_action/)
* [add_action](https://developer.wordpress.org/reference/functions/add_action/)