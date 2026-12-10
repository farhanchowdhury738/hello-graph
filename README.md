# GitHub Contribution Graph Art

## Step 1: Open CMD And Type
```cmd
powershell
```

## Step 2: Generate Your Name

Copy and run the following code:

```powershell
mkdir farhan-graph
cd farhan-graph
git init -b main

$letters = @(
"11111,10000,10000,11110,10000,10000,10000",
"01110,10001,10001,11111,10001,10001,10001",
"11110,10001,10001,11110,10100,10010,10001",
"10001,10001,10001,11111,10001,10001,10001",
"01110,10001,10001,11111,10001,10001,10001",
"10001,11001,11001,10101,10011,10011,10001"
)

$start = Get-Date "2026-01-04"
$commits = 50

for ($i=0; $i -lt $letters.Count; $i++) {
    $rows = $letters[$i].Split(",")
    for ($r=0; $r -lt 7; $r++) {
        for ($c=0; $c -lt 5; $c++) {
            if ($rows[$r][$c] -eq '1') {
                $date = $start.AddDays((8+$i*6+$c)*7+$r)
                $env:GIT_AUTHOR_DATE = $date.ToString("yyyy-MM-ddT12:00:00+06:00")
                $env:GIT_COMMITTER_DATE = $env:GIT_AUTHOR_DATE
                for ($n=0; $n -lt $commits; $n++) {
                    git commit --allow-empty -m "Graph $i-$r-$c-$n" --quiet
                }
            }
        }
    }
}

Remove-Item Env:GIT_AUTHOR_DATE
Remove-Item Env:GIT_COMMITTER_DATE
```

## Customization
Modify the following values as needed:

- `$letters` — Customize your name pattern.
- `$start` — Set the first Sunday of your desired year.
- `$commits` — Adjust the contribution color intensity.
- `YOUR_USERNAME` — Replace with your GitHub username.


## Step 3: Push to GitHub

Create an empty GitHub repository named `hello-graph` **without initializing a README file**, then run the following commands:

```powershell
git remote add origin https://github.com/YOUR_USERNAME/hello-graph.git
git push -u origin main
```

## Step 4: Increase Color Intensity (Optional)

- Change `$commits = 10` to `$commits = 30`.

- Run Step 2 again (skip the first three commands), then run `git push`.

