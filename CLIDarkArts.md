## Global Find And Replace

```text
find %{pattern} | xargs sed -i '' 's/%{old_text}/%{new_text}/'
```

### Example

```text
find **/*.rb | xargs sed -i '' 's/Goliath.env/ENVIRONMENT/'
```