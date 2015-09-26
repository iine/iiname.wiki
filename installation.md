# Installation

### homebrew
```
http://brew.sh/index_ja.html
```

### install rbenv
```
brew(or apt-get) install rbenv ruby-build qt4(qmake) postgresql(postgresql-devel)
```

### install ruby
```
rbenv install 2.2.3
```

### checkout
```
git clone git@github.com:iine/iiname.git
cd iiname
```

### install bundler
```
gem install bundler --no-ri --no-rdoc
rbenv rehash
```

### bundle ins
```
bundle ins --path ./vendor/bundle -j 10
```

### start up 
```
bundle exec rails s puma
open http://localhost:3000
```