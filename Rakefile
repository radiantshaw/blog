require "asciidoctor"

task :default => :build

source_files = FileList["posts/*.adoc"]
target_files = source_files.gsub(/^posts/, "public").gsub(/\.adoc$/, ".html")

source_files.zip(target_files).each do |sf, tf|
  file tf => sf do
    Asciidoctor.convert_file sf, to_dir: "public", mkdirs: true
  end
end

task :build => target_files
