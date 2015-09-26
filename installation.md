# Installation

### homebrew
```
http://brew.sh/index_ja.html
```

### install rbenv
```
brew(or apt-get) install rbenv ruby-build
```

### install ruby
```
rbenv install 2.2.3
```

### install bundler
```
gem install bundler --no-ri --no-rdoc
```

### checkout
```
git clone git@github.com:iine/iiname.git
```

### bundle ins
```
cd iiname
bundle ins --path ./vendor/bundle -j 10
```

### start up 
```
bundle exec rails s puma
open http://localhost:3000
```