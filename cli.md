# AWS cli

## MFA considerations

Generally we encourage the enforcement of mfa for human access to aws. This can
create some issues for programmatic access


### [aws-vault](https://github.com/99designs/aws-vault)

to install on mac os x 

```
brew cask install aws-vault
```

set your iam profile

```
aws-vault add $youriamuser
```

modify your ~/.aws/config so that it has local mfa iam user profile and assumed role in 
profiles

```
[profile $youriamuser]
region=us-west-2
output=json
mfa_serial = arn:aws:iam::0123456789012:mfa/$youriamuser

[profile This]
source_profile = $youriamuser
parent_profile = $youriamuser
role_arn = arn:aws:iam::1234567890120:role/awsauth/ThisRole
mfa_serial = arn:aws:iam::0123456789012:mfa/$youriamuser

[profile That]
source_profile = $youriamuser
parent_profile = $youriamuser
role_arn = arn:aws:iam::2345678901201:role/awsauth/ThatRole
mfa_serial = arn:aws:iam::012345678901:mfa/$youriamuser

```

Here's how to execute commands on diff profiles:

```
aws-vault exec This -- aws s3 ls
aws-vault exec That -- aws s3 ls
```

Here's how to bring up a browser using a profile:

```
aws-vault login This
```


### parallelism

to install on mac os x 

```
brew cask install parallel
```

here's an example of how to execute a cli command and store the results locally
for any account profile that begin with acme:

```
mkdir /tmp/parallel && time for i in `av ls |grep ^acme | awk '{print $1}'`; do echo aws-vault  exec $i --   aws sts get-caller-identity ; done | parallel -j0 --result /tmp/parallel
```

## ZSH

### [ohmyzsh](https://ohmyz.sh/)

#### install

```
sh -c "$(curl -fsSL https://raw.github.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

#### plugins

you can install aws-vault [plugin](https://github.com/blimmer/zsh-aws-vault)

you can add plugins to ~/.zshrc, eg:

```
 79 plugins=(
 80     git
 81     # aws-vault-zsh-plugin
 82     zsh-aws-vault
 83 )
 ```

 You'll need to source to see changes take effect:

 ```
 source ~/.zshrc
 ```

#### themes

There are many diff themes you view
[here](https://github.com/ohmyzsh/ohmyzsh/wiki/Themes)

You can set theme by adding to ~/.zshrc

```
ZSH_THEME="agnoster-cust"
```

You can clone your own theme and customize to your liking:

```
cp -a  ~/.oh-my-zsh/themes/agnoster.zsh-theme   ~/.oh-my-zsh/themes/agnoster-cust.zsh-theme
```
