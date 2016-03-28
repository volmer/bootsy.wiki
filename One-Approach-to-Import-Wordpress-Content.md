```ruby
require 'action_view'
require 'nokogiri'

namespace :wordpress do
  desc 'Import Worpress Posts'

  task import_posts: :environment do |_, _args|
    Bootsy::ImageGallery.destroy_all
    Bootsy::Image.destroy_all
    Article.destroy_all
    counters = {articles: 0, images: 0, bootsy_image: 0}
    errors = []
    File.open('lib/post.xml') do |file|
      items = Nokogiri::XML(file).xpath('//channel//item')
      items.each do |item|
        begin
          counters[:articles] += 1
          article = Article.create(
            title: item.at_xpath('title').text.strip,
            shorthand: item.at_xpath('wp:post_name').text.strip,
            body: item.at_xpath('content:encoded').text,
            bootsy_image_gallery: Bootsy::ImageGallery.create
          )
          article.save(validate: false)
          article.update_column(:created_at, item.at_xpath('wp:post_date_gmt').text)
          images = item.at_xpath('content:encoded').text.scan(/"([a-z\-_0-9\/\:\.]*\.(jpg|jpeg|png|gif))"/i)
          if images.any?
            amount_of_images = 0
            images.each do |image|
              counters[:images] += 1
              bootsy_image = Bootsy::Image.new(remote_image_file_url: image.first.sub(/^http:/, 'https:'), image_gallery: article.bootsy_image_gallery)
              if bootsy_image.valid?
                article.bootsy_image_gallery.images << bootsy_image
                article.update_column(:body, article.body.gsub(image.first, article.bootsy_image_gallery.images[amount_of_images].image_file.large.url).gsub(image.first.sub(/^http:/, 'https:'), article.bootsy_image_gallery.images[amount_of_images].image_file.large.url).gsub(image.first.sub(/^https:/, 'http:'), article.bootsy_image_gallery.images[amount_of_images].image_file.large.url))
                article.save(validate: false)
                counters[:bootsy_image] += 1
                amount_of_images += 1
              else
                bootsy_image = Bootsy::Image.new(remote_image_file_url: image.first.sub(/^https:/, 'http:'), image_gallery: article.bootsy_image_gallery)
                if bootsy_image.valid?
                  article.bootsy_image_gallery.images << bootsy_image
                  article.update_column(:body, article.body.gsub(image.first, article.bootsy_image_gallery.images[amount_of_images].image_file.large.url).gsub(image.first.sub(/^http:/, 'https:'), article.bootsy_image_gallery.images[amount_of_images].image_file.large.url).gsub(image.first.sub(/^https:/, 'http:'), article.bootsy_image_gallery.images[amount_of_images].image_file.large.url))
                  article.save(validate: false)
                  counters[:bootsy_image] += 1
                  amount_of_images += 1
                else
                  errors << "article #{article.id}, bootsy_image failed; #{bootsy_image.errors.full_messages.join('. ')}"
                end
              end
            end
            article.save
          end
        rescue StandardError => e
          puts "#{e}"
          next
        end
      end
    end
    puts "Status:"
    counters.each_pair { |k, v| puts "#{k}: #{v}"}
    if errors.present?
      puts "Errors: #{errors.count}"
      errors.each { |e| puts e }
    end
  end
end
```