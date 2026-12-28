name: Update profile dashboard
on:
  workflow_dispatch:
  schedule:
    - cron: '30 2 * * *'
permissions:
  contents: write
concurrency:
  group: profile-dashboard
  cancel-in-progress: true
jobs:
  generate:
    runs-on: ubuntu-latest
    timeout-minutes: 5
    steps:
      - uses: actions/checkout@v4
      - name: Generate dashboard from GitHub data
        env:
          GH_TOKEN: ${{ github.token }}
          PROFILE_USER: ${{ github.repository_owner }}
        run: |
          python3 - <<'PYTHON'
          import os, json, urllib.request, html, datetime as dt, collections
          from pathlib import Path
          
          QUERY = """query($login:String!) {
           user(login:$login) {
            login followers { totalCount }
            repositories(first:100, privacy:PUBLIC, ownerAffiliations:[OWNER], isFork:false, orderBy:{field:PUSHED_AT,direction:DESC}) {
             totalCount nodes { name stargazerCount languages(first:20,orderBy:{field:SIZE,direction:DESC}) { edges { size node { name color } } } }
            }
            contributionsCollection {
              totalCommitContributions totalPullRequestContributions totalIssueContributions
              contributionCalendar { totalContributions weeks { contributionDays { date weekday contributionCount } } }
            }
           }
          }"""
          
          def fetch():
              req = urllib.request.Request("https://api.github.com/graphql",
                  data=json.dumps({"query": QUERY, "variables":{"login":os.environ["PROFILE_USER"]}}).encode(),
                  headers={"Authorization":"Bearer "+os.environ["GH_TOKEN"],"Content-Type":"application/json","User-Agent":"ProfileDashboard"})
              with urllib.request.urlopen(req, timeout=30) as response:
                  result=json.load(response)
              if result.get("errors") or not result.get("data",{}).get("user"):
                  raise RuntimeError("GitHub API could not return the required public data: "+str(result.get("errors",[])))
              return result["data"]["user"]
          
          def dashboard(user):
              c=user["contributionsCollection"]; cal=c["contributionCalendar"]
              repo=user["repositories"]; nodes=repo["nodes"]
              commits=c["totalCommitContributions"]; prs=c["totalPullRequestContributions"]; issues=c["totalIssueContributions"]
              total=cal["totalContributions"]; followers=user["followers"]["totalCount"]; stars=sum(n["stargazerCount"] for n in nodes)
              days={dt.date.fromisoformat(d["date"]):d["contributionCount"] for w in cal["weeks"] for d in w["contributionDays"]}
              dates=sorted(days); longest=running=0; last=None
              for day in dates:
                  running=(running+1 if last and day-last==dt.timedelta(days=1) else 1) if days[day] else 0
                  longest=max(longest,running); last=day
              current=0
              if dates:
                  end=dates[-1]
                  if not days[end]: end-=dt.timedelta(days=1)
                  while days.get(end,0)>0: current+=1; end-=dt.timedelta(days=1)
              totals=collections.Counter(); colors={}
              for n in nodes:
                  for e in n["languages"]["edges"]:
                      name=e["node"]["name"]; totals[name]+=e["size"]; colors[name]=e["node"]["color"] or "#A0B3C7"
              W=960; H=792; svg=[f'<svg xmlns="http://www.w3.org/2000/svg" width="{W}" height="{H}" viewBox="0 0 {W} {H}" role="img" aria-labelledby="title"><title id="title">Public GitHub activity dashboard</title>']
              def rect(x,y,w,h,fill="#111B24",stroke="#283C48",r=12):
                  svg.append(f'<rect x="{x}" y="{y}" width="{w}" height="{h}" rx="{r}" fill="{fill}" stroke="{stroke}"/>')
              def txt(x,y,t,size=16,color="#DAE7EA",weight=400,anchor="start"):
                  svg.append(f'<text x="{x}" y="{y}" font-family="system-ui,Segoe UI,Arial,sans-serif" font-size="{size}" font-weight="{weight}" fill="{color}" text-anchor="{anchor}">{html.escape(str(t))}</text>')
              green="#38F7A3"; pink="#E66BAD"; muted="#91A8B7"
              rect(1,1,958,790,"#0B1118","#28413C",18)
              txt(24,37,"DEVELOPER DASHBOARD",22,green,750); txt(936,37,"@"+user["login"],15,muted,500,"end")
              txt(24,60,"GitHub data • activity in the last 12 months",12,muted)
              rect(20,76,920,105); txt(36,100,"TECHNICAL TOOLKIT",13,green,700)
              icons=[("C++","#00599C"),("HTML","#E34F26"),("CSS","#1572B6"),("JS","#B39A18"),("TS","#3178C6"),("React","#137F9E"),("Node","#37833F"),("Git","#D4553D"),("Cloud","#3F73CA"),("Docker","#1976B8")]
              for i,(label,col) in enumerate(icons):
                  x=36+88*i
                  rect(x,111,77,52,col,"none",8); txt(x+38.5,143,label,15,"#FFFFFF",750,"middle")
              rect(20,193,451,215); rect(483,193,457,215)
              txt(36,220,"MOST USED LANGUAGES",15,pink,700); txt(499,220,"GITHUB STATISTICS",15,pink,700)
              den=sum(totals.values())
              if den:
                  pos=36
                  for name,num in totals.most_common():
                      width=415*num/den
                      svg.append(f'<rect x="{pos:.2f}" y="237" width="{width:.2f}" height="10" fill="{html.escape(colors[name])}"/>')
                      pos+=width
                  for i,(name,num) in enumerate(totals.most_common(6)):
                      y=271+i*20; rect(37,y-10,9,9,colors[name],"none",2); txt(54,y,name,13); txt(452,y,f"{100*num/den:.1f}%",13,muted,400,"end")
              else: txt(36,270,"No public source-language data yet.",14,muted)
              for i,(label,num) in enumerate([("Public repositories",repo["totalCount"]),("Stars on sampled repos",stars),("Commit contributions",commits),("Pull requests opened",prs),("Issues opened",issues),("Followers",followers)]):
                  y=248+i*24; txt(500,y,label,14,muted,500); txt(919,y,num,15,green,700,"end")
              rect(20,420,920,128)
              txt(36,445,"CONTRIBUTION STREAK",15,pink,700)
              for x,value,label in [(176,total,"Total contributions"),(480,current,"Current streak (days)"),(784,longest,"Longest streak (days)")]:
                  txt(x,496,value,34,green,750,"middle"); txt(x,520,label,13,muted,500,"middle")
              rect(20,560,920,102)
              txt(36,586,"DEVELOPER MILESTONES",15,pink,700)
              for i,(label,value,met) in enumerate([("FIRST REPO",repo["totalCount"],repo["totalCount"]>=1),("FIRST COMMIT",commits,commits>=1),("10 CONTRIBUTIONS",total,total>=10),("FIRST PULL REQUEST",prs,prs>=1)]):
                  x=36+i*225; rect(x,599,215,43,"#132E25" if met else "#17222E","#285646" if met else "#34414B",8)
                  txt(x+11,617,label,11,green if met else muted,700); txt(x+11,633,"Unlocked" if met else "In progress",10,muted)
                  txt(x+200,628,"✓" if met else "○",19,green if met else muted,700,"end")
              rect(20,674,920,86)
              txt(36,698,"RECENT ACTIVITY",14,pink,700)
              for i,w in enumerate(cal["weeks"][-53:]):
                  for d in w["contributionDays"]:
                      count=d["contributionCount"]; fill=("#17242F" if not count else "#1C694D" if count<=2 else "#279E6D" if count<=5 else green)
                      rect(36+i*13,707+d["weekday"]*7,10,5,fill,"none",1)
              txt(916,728,"PUBLIC",12,green,700,"end")
              txt(24,780,"Languages: bytes in up to 100 owned, non-fork public repositories. Milestones are custom, not official GitHub awards.",11,muted)
              svg.append("</svg>")
              return "\n".join(svg)
          if __name__=="__main__":
              data=fetch()
              path=Path("profile/dashboard.svg");path.parent.mkdir(parents=True,exist_ok=True)
              path.write_text(dashboard(data),encoding="utf-8")
          PYTHON
      - name: Save updated dashboard
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git add profile/dashboard.svg
          if git diff --cached --quiet; then
            echo "Dashboard unchanged"
          else
            git commit -m "Update profile dashboard"
            git push
          fi
