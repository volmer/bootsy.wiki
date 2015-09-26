Below is script to import wordpress images 

`require 'action_view'`
`namespace :wordpress do`
  `desc 'Import Worpress Posts'`
  `task import_posts: :environment do |_, _args|`
    `user_id = User.first[:id]`
    `Blogit::Post.destroy_all`
    `File.open('lib/post.xml') do |file|`
      `items = Nokogiri::XML(file).xpath('//channel//item')`
      `items.each do |item|`
        `begin`
          `post = Blogit::Post.create(`
            `title: item.at_xpath('wp:post_name').text.strip,`
            `body: item.at_xpath('content:encoded').text,`
            `blogger_id: user_id,`
            `bootsy_image_gallery: Bootsy::ImageGallery.create`
          `)`
          `images = item.at_xpath('content:encoded').text.scan(/"([a-z\-_0-9\/\:\.]*\.(jpg|jpeg|png|gif))"/i)`
          `post.save(validate: false)`
          `post.update_column(:created_at, item.at_xpath('wp:post_date_gmt').text + ' +0000')`
          `if images.any?`
            `images.each do |image|`
              `post.remote_feature_image_url = image.first`
              `post.bootsy_image_gallery.images << Bootsy::Image.create(remote_image_file_url: image.first)`
            `end`
            `post.save`
          `end`
        `rescue StandardError => e`
          `puts "#{e}"`
          `next`
        `end`
      `end`
    `end`
  `end`
`end`