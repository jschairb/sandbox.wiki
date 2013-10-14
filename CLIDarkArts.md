## Global Find And Replace

```text
find %{pattern} | xargs sed -i '' 's/%{old_text}/%{new_text}/'
```

### Example

```text
find **/*.rb | xargs sed -i '' 's/Goliath.env/ENVIRONMENT/'
```

## Print Files Above A Certain Size: 

```text
find . -type f -size +XXXk -exec ls -lh {} \; | awk '{ print $9 ": " $5 }' 
```