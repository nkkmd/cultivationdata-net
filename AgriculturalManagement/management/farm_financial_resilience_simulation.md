# 農業経営を守るための資金設計モデルの数理的定式化とシミュレーション

**最終更新日：2026-12-29**

## 1. 概要と背景

年間の営業利益が357万円あり、金融資産も660万円ある農家が、最初の収穫を迎える前に資金不足に陥ることはあるでしょうか。

例えば、資材の購入が3〜4月に集中し、最初の売上代金が入るのが6月なら、問題になるのは5月末までの支払いです。年末に利益が残っても、春の支払日に使える現金が十分にあるとは限りません。

本稿では「[農業経営を守るための資金設計 ― 本業・保険・自己資金の3つの備え ―](https://www.cultivationdata.net/md-to-web.html?md=AgriculturalManagement/management/farm_financial_resilience.md&bc=agricultural-management)」の考え方を、Pythonで試せる月次モデルにまとめます。架空の農園の5年間を1万通り試算し、次の3点を調べます。

1. **本業の採算**　収量や単価が下がったとき、平常年の利益でどこまで損失を吸収できるか。
2. **保険の効果**　減収の一部が補てんされても、入金までの支払いを賄えるか。
3. **自己資金の配分**　金融資産の総額が同じでも、すぐ使える現金を増やすと、資金不足の頻度はどれだけ変わるか。

### 試算する農園の条件

金額はすべて万円です。例では1月を期首とし、2つの作目の売上が異なる時期に入金されます。

| 項目 | 初期設定 |
|---|---:|
| 作目1の平常売上 | 800（9〜11月に30％・40％・30％） |
| 作目2の平常売上 | 400（6〜8月に40％・40％・20％） |
| 年間固定費・資材費・収量比例費 | 288・390・100 |
| 年間保険料・減価償却費 | 15・50 |
| 年間の家計への支出・借入元利返済・納税 | 144・60・30 |
| A　日々の決済に使う現金 | 300 |
| B　危機対応資産 | 260（売却の翌月に着金） |
| C　長期運用資産 | 100（試算期間中は取り崩さない） |
| 最低現金残高・別枠の撤退予備費 | 50・100 |

平常年の営業利益は、1,200 − 288 − 390 − 100 − 15 − 50 ＝ **357万円**です。資金繰りでは、現金の支払いを伴わない減価償却費を除き、家計への支出、元利返済、納税を加味します。年間の純入出金は平常条件で357 ＋ 50 − 144 − 60 − 30 ＝ **173万円**です。

---

## 2. 数理モデルの定義

### 2.1 収量・単価と売上（Revenue）

作目 $j$ の平常収量と単価を $\bar Q_j,\bar P_j$ とします。各年の収量と単価は、それぞれ標準正規乱数を用いて次のように生成します。添字の年と試行番号は省略します。

$$
Q_j=\bar Q_j\exp(\sigma_Q Z_{Q,j}-\sigma_Q^2/2)
$$

$$
P_j=\bar P_j\exp(\sigma_P Z_{P,j}-\sigma_P^2/2)
$$

$$
R=\sum_j Q_jP_j
$$

数量と単価の対数変動の標準偏差はそれぞれ0.15、0.10です。共通の乱数を使い、同じ作目の収量と単価の相関を−0.25、作目間の収量同士・単価同士の相関を0.50、前年からのショックの持続性を0.25とします。これらは乱数の相関です。数量と単価が連動するため、平均売上は平常売上と完全には一致しません。

年間売上は作目ごとの入金割合で各月に振り分けます。以下の本業の計算は期首の物価水準で行い、資金繰りに移す際に対象費目を年率2％で調整します。

### 2.2 加工による回復と保険金（Risk Mitigation and Insurance）

販売できなかった農産物の一部を加工に回すと仮定します。追加売上 $S$ は、売上減少額のうち回復できる額と、実際に生産・販売できる額の小さい方です。

$$
S=\min\{\gamma\max(0,\bar R-R),\ p\min(q,a,d)\}
$$

* $\gamma$ は売上減少に対する回復割合、$p$ は加工品単価です。
* $q$ は余剰原料から作れる数量、$a$ は加工能力、$d$ は販売可能量です。原料量は平常売上を重みにした収量倍率に比例させます。
* 加工品は期末に販売し、追加売上の40％を加工費に充てます。

保険の基準収入を $G$、補償限度割合を $c$、支払率を $k$、加工売上のうち対象に含める割合を $\eta$ として、年間の補てん見込額 $H$ を次のように近似します。

$$
H=k\max\{0,cG-(R+\eta S)\}
$$

例では $G=1200$、$c=k=0.9$、$\eta=0.5$ です。主力売上が900万円で、加工による追加売上が50万円なら、補てん見込額は0.9 ×（1,080 − 925）＝ **139.5万円**です。期末から6か月後に受け取る設定なら、初年度分が現金になるのは翌年6月です。試算期間外に入金される分は残高に含めません。

### 2.3 月別の資金残高（Cash Flow）

月 $t$ の入金から、事業の現金支出、元利返済、税金、設備代、家計への支出を差し引いた額を $CF_t$ とします。保険金は入金月に一度だけ含めます。金融資産間の振替は別に扱います。

Bの売却額を $W_t$、着金までの月数を $\ell$、売却手数料率を $f$、B・Cへの積立額を $D_{B,t},D_{C,t}$ とすると、月末の各残高は次のようになります。

$$
A_t=A_{t-1}+CF_t+(1-f)W_{t-\ell}-D_{B,t}-D_{C,t}
$$

$$
B_t=B_{t-1}(1+r_{B,t})-W_t+D_{B,t}
$$

$$
C_t=C_{t-1}(1+r_{C,t})+D_{C,t}
$$

* **売却**　着金に時間がかかる場合は、現金と未着金の合計がAの目標額を下回ると、不足分をBの残高の範囲で売却します。即時換金の場合は最低残高を割る分だけ補います。
* **積立**　年末に未着金がなければ、Aの目標を超えた分でBを目標まで積み直します。残りをCに回す機能は初期設定でオフです。
* **運用**　B・Cの年間の元利合計倍率をそれぞれ12乗根で月次に換算します。共通の収量ショックと資産の対数収益率に相関を持たせます。

### 2.4 経営の余力を測る4つの指標

**① 累積資金不足確率**

試行数を $N$、計画月数を $M$、月ごとの最低現金残高を $u_t$ とします。期首または月末に一度でも現金が最低残高を割った試行の割合です。複数回割り込んでも1件と数えます。

$$
\widehat\Psi_M=\frac{1}{N}\sum_{i=1}^{N}\mathbf{1}\left\{\min_{0\le t\le M}(A_{i,t}-u_t)<0\right\}
$$

**② 本業の損失吸収力（SAR）**

平常時の営業利益を $\bar\Pi$、各試行の営業利益を $\Pi_i$ とし、利益減少額の80％点で平常時の利益を割ります。保険料は費用に含め、受取保険金は営業利益から除きます。

$$
\mathrm{SAR}=\frac{\bar\Pi}{\mathrm{VaR}_{80\%}(\max(0,\bar\Pi-\Pi_i))}
$$

1以上なら、その減少額の範囲で営業赤字を回避できます。分母がゼロなら値を表示しません。

**③ 自己資金の充足率（RFC）**

まず、全額を現金で保有した場合に必要な期首資金 $L_i$ を各試行で求めます。開始時点の累積収支はゼロです。

$$
L_i=\max_{0\le t\le M}\left(u_t-\sum_{s=1}^t CF_{i,s}\right)
$$

$L_i$ が大きい方から5％の平均を $\mathrm{TVaR}_{95\%}$ とします。Bの想定値下がり率を $h$、別枠の撤退予備費を $E$ とします。

$$
\mathrm{RFC}=\frac{A_0+B_0(1-h)(1-f)}{\mathrm{TVaR}_{95\%}(L)+E}
$$

保険金は既に純入出金に含まれます。ここでの撤退予備費は必要額の比較用で、各月の現金からは控除しません。

**④ 本業悪化時の資産防衛力（CCS）**

各年の加工込み売上が低い方から10％の試行を集めた集合を $J$ とします。対象資産 $b$ の年間収益率を、同じ試行に絞って平均します。

$$
\mathrm{CCS}_b=\frac{1}{|J|}\sum_{i\in J}r_{b,i}
$$

平均に加え、集合内での下位5％平均と損失を出した割合を求めます。本業悪化と運用損失が同時に起きた確率は、全試行を分母にします。

---

## 3. Pythonによるシミュレーションコード

Python 3.10以上とNumPy 1.24以上を使用します。以下のコード全体を `farm_financial_resilience.py` として保存すると、外部の設定ファイルがなくても実行できます。

```bash
python3 -m pip install "numpy>=1.24"
python3 farm_financial_resilience.py --out results
```

Google Colabでは、空のコードセルの先頭に `%%writefile farm_financial_resilience.py` と書き、その下に次のPythonコード全文を貼り付けて実行します。別のセルで `!python farm_financial_resilience.py --out results` を実行してください。

```python
"""農業経営を守るための資金設計。金額は万円。Python 3.10+, NumPy 1.24+。"""
import argparse
import csv
import json
import math
from pathlib import Path

import numpy as np

HERE = Path(__file__).resolve().parent
DEFAULT = {
    "years": 5, "paths": 10000, "seed": 42, "target_probability": .01,
    "cash": 300, "reserve": 260, "long_term": 100, "floor": 50,
    "cash_target": 300, "reserve_target": 260, "exit_cost": 100,
    "reserve_haircut": .03, "sale_fee": .005, "delay_months": 1,
    "invest_surplus": False, "inflation": .02,
    "reserve_return": .01, "reserve_vol": .025,
    "long_return": .04, "long_vol": .18, "market_corr": .25,
    "yield_vol": .15, "price_vol": .1, "qp_corr": -.25, "persistence": .25,
    "crop_corr": .5, "cost_vol": .06,
    "crops": [
        {"quantity": 100, "price": 8, "sales": [0,0,0,0,0,0,0,0,30,40,30,0]},
        {"quantity": 50, "price": 8, "sales": [0,0,0,0,0,40,40,20,0,0,0,0]}
    ],
    "processing": {"gamma": .25, "price": 1, "raw": 80, "capacity": 60,
                   "demand": 50, "cost_ratio": .4, "insured_share": .5},
    "insurance": {"base": 1200, "coverage": .9, "rate": .9, "lag": 6,
                  "annual_premium": 15, "premium_month": 1},
    "fixed": [24]*12, "inputs": [10,20,80,90,40,40,30,30,20,10,10,10],
    "volume_cost": [0,0,0,0,0,20,20,10,15,20,15,0],
    "depreciation": 50, "living": [12]*12, "debt": [5]*12,
    "tax": [0,0,20,0,0,0,0,0,0,0,0,10], "capex": [0]*12,
    "other": [0]*12, "loans": [0]*12, "prior_insurance": [0]*12,
    "events": [],
    "stresses": {
        "連続不作": {"years":[1,2,3], "yield_factor":.65},
        "単価下落": {"years":[1], "price_factor":.7},
        "資材高": {"years":[1], "cost_factor":1.5},
        "入金遅延": {"extra_lag":3},
        "複合": {"years":[1,2], "yield_factor":.7, "cost_factor":1.5,
               "market_factor":.8, "repair":80, "month":4, "extra_lag":3}
    }
}
MONTHLY = ('fixed','inputs','volume_cost','living','debt','tax','capex',
           'other','loans','prior_insurance')


def check(c):
    def bounds(x, low=0, high=math.inf, integer=False):
        if (type(x) not in (int, float) or not math.isfinite(x)
                or not low <= x <= high or (integer and type(x) is not int)):
            raise ValueError(f'設定範囲外 {x!r} ({low}〜{high})')

    def months(v):
        if len(v) != 12:
            raise ValueError('月別配列は12個必要です')
        for x in v:
            bounds(x)

    def keys(obj, ref):
        if obj.keys() != ref.keys():
            raise ValueError(f'設定キーを確認してください {obj.keys() ^ ref.keys()}')

    keys(c, DEFAULT)
    for k in MONTHLY:
        months(c[k])
    for k in ('paths','years','seed','delay_months'):
        bounds(c[k], {'paths':200, 'years':1}.get(k, 0), integer=True)
    if type(c['invest_surplus']) is not bool:
        raise ValueError('invest_surplus は true または false')
    for k in ('cash','reserve','long_term','floor','cash_target','reserve_target',
              'exit_cost','depreciation','yield_vol','price_vol','cost_vol',
              'reserve_vol','long_vol'):
        bounds(c[k])
    bounds(c['cash_target'], c['floor'])
    for k in ('target_probability','sale_fee','reserve_haircut'):
        bounds(c[k], 0, 1)
        if c[k] == 1:
            raise ValueError(k + ' は1未満')
    for k in ('qp_corr','market_corr','persistence'):
        bounds(c[k], -1, 1)
    bounds(c['crop_corr'], 0, 1)
    for k in ('inflation','reserve_return','long_return'):
        bounds(c[k], -.999999)
    if not c['crops']:
        raise ValueError('作目が必要です')
    for crop in c['crops']:
        keys(crop, DEFAULT['crops'][0])
        months(crop['sales'])
        bounds(crop['quantity'], 1e-12)
        bounds(crop['price'], 1e-12)
        if sum(crop['sales']) <= 0:
            raise ValueError('販売比率の合計は正にしてください')
    for group in ('insurance','processing'):
        keys(c[group], DEFAULT[group])
        for k, v in c[group].items():
            bounds(v, 0, 1 if k in ('coverage','rate','gamma','insured_share') else math.inf)
    bounds(c['insurance']['lag'], 1, integer=True)
    bounds(c['insurance']['premium_month'], 1, 12, True)
    for e in c['events']:
        keys(e, dict(year=0, month=0, amount=0))
        bounds(e['year'], 1, c['years'], True)
        bounds(e['month'], 1, 12, True)
        bounds(e['amount'], -math.inf)
    for name, s in c['stresses'].items():
        if not name or name == '基準' or set(s) - {
                'years','month','repair','extra_lag','yield_factor',
                'price_factor','cost_factor','market_factor'}:
            raise ValueError(f'ストレス設定を確認してください {name}')
        for year in s.get('years', []):
            bounds(year, 1, integer=True)
        for k in ('repair','yield_factor','price_factor','cost_factor','market_factor'):
            bounds(s.get(k, 0))
        bounds(s.get('extra_lag', 0), 0, integer=True)
        bounds(s.get('month', 1), 1, 12, True)


def tail(x, fraction=.05, low=False):
    """経験分布の端の平均。端数は境界の観測値に比例配分。"""
    ordered = np.sort(x)
    if not low:
        ordered = ordered[::-1]
    size = round(len(x)*fraction, 10)
    k = int(size)
    return (ordered[:k].sum() + (size-k)*ordered[min(k,len(x)-1)]) / size


def required(cf, floors):
    cumulative = np.cumsum(cf, axis=1)
    return np.maximum(floors[0], (floors[1:] - cumulative).max(axis=1))


def capital(needs, target):
    return np.sort(needs)[len(needs)-1-math.floor(target*len(needs)+1e-10)]


def factor(z, vol):
    return np.exp(vol*z - .5*vol**2)


def mix(a, b, rho):
    return rho*a + math.sqrt(1-rho*rho)*b


def generate(c, s):
    """同じシードで各ストレスを比較。ショックは年次、決済は月次。"""
    n, years = c['paths'], c['years']
    rng = np.random.default_rng(c['seed'])
    m = years*12
    flows = np.zeros((n,m))
    pay = np.zeros_like(flows)
    pay[:,:12] = c['prior_insurance']
    ins, proc = c['insurance'], c['processing']
    arr = {k:np.array(c[k], float) for k in MONTHLY}
    sales0 = sum(g['quantity']*g['price'] for g in c['crops'])
    profit0 = (sales0 - sum(arr[k].sum() for k in ('fixed','inputs','volume_cost'))
               - c['depreciation'] - ins['annual_premium'])
    market = np.empty((years,2,n))
    annual = []
    prev = None
    for y in range(years):
        active = y+1 in s.get('years',[])
        def shock(key, default=1):
            return s.get(key, default) if active else default

        z = rng.standard_normal((5+2*len(c['crops']),n))
        if prev is not None:
            z = mix(prev,z,c['persistence'])
        prev = z
        idx = slice(12*y,12*y+12)
        scale = (1+c['inflation'])**y
        sales = np.zeros((n,12))
        volume = np.zeros(n)
        for j,g in enumerate(c['crops']):
            common = math.sqrt(c['crop_corr'])
            qz = mix(z[0],z[5+2*j],common)
            pz = mix(qz,mix(z[1],z[6+2*j],common),c['qp_corr'])
            q = factor(qz,c['yield_vol'])*shock('yield_factor')
            p = factor(pz,c['price_vol'])*shock('price_factor')
            base = g['quantity']*g['price']
            volume += base*q/sales0
            sales += (base*q*p)[:,None]*(np.array(g['sales'])/sum(g['sales']))
        revenue = sales.sum(axis=1)
        extra = np.minimum(proc['gamma']*np.maximum(0,sales0-revenue),
            proc['price']*np.minimum(volume*proc['raw'],min(proc['capacity'],proc['demand'])))
        # 加工は期末一括。対象になる分だけ年間対象収入に加算。
        cost = (arr['fixed'] + volume[:,None]*arr['volume_cost'] +
                (factor(z[2],c['cost_vol'])*shock('cost_factor'))[:,None]*arr['inputs'])
        cost[:,ins['premium_month']-1] += ins['annual_premium']
        cost[:,-1] += proc['cost_ratio']*extra
        cost[:,s.get('month',1)-1] += shock('repair',0)/scale
        profit = revenue+extra-cost.sum(axis=1)-c['depreciation']
        flows[:,idx] = (scale*(sales-cost-arr['living']) + arr['other']+arr['loans']
                        -arr['tax']-arr['debt']-arr['capex'])
        flows[:,12*y+11] += scale*extra
        amount = ins['rate']*np.maximum(0,ins['coverage']*ins['base']
                                        - revenue-proc['insured_share']*extra)*scale
        due = 12*y+11+ins['lag']+s.get('extra_lag',0)
        if due < m:
            pay[:,due] += amount
        order = np.argsort(revenue+extra,kind='stable')[:math.ceil(n*.1)]
        loss = np.maximum(0,profit0-profit)
        var = np.quantile(loss,.8,method='inverted_cdf')
        row = {'年':y+1,'平常利益':profit0,'減少額80%点':var,
               'SAR':profit0/var if var>1e-9 else None,
               '補てん見込平均':amount.mean(),'保険入金平均':pay[:,idx].sum(axis=1).mean()}
        for j,(key,label) in enumerate([('reserve','B'),('long','C')]):
            risk = mix(z[0],z[3+j],c['market_corr'])
            growth = ((1+c[key+'_return'])*factor(risk,c[key+'_vol'])
                      *shock('market_factor'))
            market[y,j] = growth**(1/12)
            bad = growth[order]-1
            row.update({label+' CCS':bad.mean(),label+' 下位5%平均':tail(bad,low=True),
                        label+' 条件付損失率':(bad<0).mean(),
                        label+' 同時損失確率':(bad<0).sum()/n})
        annual.append(row)
    for e in c['events']:
        flows[:,12*(e['year']-1)+e['month']-1] += e['amount']
    return flows+pay, pay, market, annual


def balances(c, cf, pay, market, floors):
    n,m = cf.shape
    a,b,d = (np.full(n,c[k],float) for k in ('cash','reserve','long_term'))
    first = np.where(a < floors[0],0,m+1)
    rows = []
    delay = c['delay_months']
    pending = {}
    outstanding = np.zeros(n)
    fee = c['sale_fee']
    for t in range(m):
        y = t//12
        scale = (1+c['inflation'])**y
        b *= market[y,0]
        d *= market[y,1]
        received = pending.pop(t,np.zeros(n))
        outstanding -= received
        a += cf[:,t]+received
        # 着金に時間がかかる場合は目標額割れで発注。将来の収支は参照しない。
        trigger = (c['cash_target']*scale if delay else floors[t+1])
        sell = np.minimum(b,np.maximum(0,trigger-a-outstanding)/(1-fee))
        b -= sell
        net = sell*(1-fee)
        if delay:
            pending[t+delay] = net
            outstanding += net
        else:
            a += net
            received += net
        # 年末だけ余剰を再配分。未着金がある間は積み立てない。
        invest = np.zeros(n)
        if t%12 == 11:
            surplus = np.where(outstanding<1e-8,np.maximum(0,a-c['cash_target']*scale),0)
            top = np.minimum(surplus,np.maximum(0,c['reserve_target']*scale-b))
            b += top
            invest = surplus if c['invest_surplus'] else top
            d += invest-top
            a -= invest
        first = np.where((first>m)&(a<floors[t+1]-1e-9),t+1,first)
        q = np.quantile(a,[.05,.5,.95])
        rows.append({'通算月':t+1,'年':y+1,'月':t%12+1,'最低残高':floors[t+1],
                     'A下位5%点':q[0],'A中央値':q[1],'A上位5%点':q[2],
                     '月末不足割合':(a<floors[t+1]-1e-9).mean(),
                     '累積不足確率':(first<=m).mean(),'初回不足件数':int((first==t+1).sum()),
                     '例1純入出金':cf[0,t],'例1うち保険入金':pay[0,t],
                     '例1売却額':sell[0],'例1着金':received[0],'例1積立':invest[0],
                     '例1A':a[0],'例1B':b[0],'例1C':d[0],'例1未着金':outstanding[0],
                     '例1実質総額':(a[0]+b[0]+d[0]+outstanding[0])/scale})
    return first,rows


def run(c,s=None):
    check(c)
    cf,pay,market,annual = generate(c,s or {})
    m = cf.shape[1]
    floors = c['floor']*(1+c['inflation'])**(np.maximum(0,np.arange(m+1)-1)//12)
    needs = required(cf,floors)
    first,monthly = balances(c,cf,pay,market,floors)
    failures = first[first<=m]
    p = len(failures)/len(first)
    tvar = tail(needs)
    denom = tvar+c['exit_cost']
    available = c['cash']+c['reserve']*(1-c['reserve_haircut'])*(1-c['sale_fee'])
    goal = capital(needs,c['target_probability'])
    summary = {'累積不足確率':p,'標準誤差':math.sqrt(p*(1-p)/len(first)),
               '期首不足件数':int((first==0).sum()),
               '不足時の初回月中央値':np.median(failures) if len(failures) else None,
               '現金のみ必要期首額':goal,'現金のみ追加額対A':max(0,goal-c['cash']),
               '必要額TVaR95':tvar,'評価額A+B':available,
               'RFC':available/denom if denom else None,
               '初年SAR':annual[0]['SAR'],'初年B CCS':annual[0]['B CCS'],
               '初年C CCS':annual[0]['C CCS']}
    return summary,annual,monthly


def write_csv(path,rows):
    with path.open('w',encoding='utf-8-sig',newline='') as f:
        writer = csv.DictWriter(f,fieldnames=list(rows[0]))
        writer.writeheader()
        for row in rows:
            writer.writerow({k:round(float(v),8) if isinstance(v,(float,np.floating)) else v
                             for k,v in row.items()})


def main():
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument('--config',type=Path,help='JSON設定。省略時は内蔵例')
    parser.add_argument('--out',type=Path,default=Path('results'))
    parser.add_argument('--base-only',action='store_true',help='基準のみ')
    parser.add_argument('--init',type=Path,help='設定例を書き出して終了')
    args = parser.parse_args()
    if args.init:
        with args.init.open('x',encoding='utf-8') as f:
            json.dump(DEFAULT,f,ensure_ascii=False,indent=2)
        return
    c = json.loads(args.config.read_text(encoding='utf-8-sig')) if args.config else DEFAULT
    check(c)
    np.seterr(over='raise',invalid='raise')
    scenarios = {'基準':{}}
    if not args.base_only:
        scenarios.update(c['stresses'])
    groups = [[],[],[]]
    for name,s in scenarios.items():
        summary,annual,monthly = run(c,s)
        for group,rows in zip(groups,([summary],annual,monthly)):
            group.extend({'条件':name,**r} for r in rows)
        rfc = summary['RFC']
        print(name, f"累積不足 {summary['累積不足確率']:.2%}",
              f"現金のみ必要期首額 {summary['現金のみ必要期首額']:.1f}万円",
              'RFC',round(rfc,3) if rfc is not None else '算出不可')
    args.out.mkdir(parents=True,exist_ok=True)
    for filename,rows in zip(('summary','annual','monthly'),groups):
        write_csv(args.out/(filename+'.csv'),rows)
    (args.out/'settings.json').write_text(json.dumps(c,ensure_ascii=False,indent=2),
                                           encoding='utf-8')


if __name__ == '__main__':
    main()
```

### 自園の条件に変更する方法

次の1行目で設定例を書き出し、`my_farm.json` を編集してから2行目を実行します。既存の設定ファイルは上書きしません。結果の保存先は試算ごとに変えてください。

```bash
python3 farm_financial_resilience.py --init my_farm.json
python3 farm_financial_resilience.py --config my_farm.json --out my_results
```

最初に月別の入出金を合わせ、次に収量や単価の変動幅を変えると、何が結果を動かしたかを追いやすくなります。

| 設定項目 | 内容 |
|---|---|
| `years`, `paths`, `seed` | 計画年数、試行数、乱数の種。条件比較では同じ値に固定 |
| `crops` | 作目ごとの年間数量、単価、期首から12か月の入金割合 |
| `fixed`, `inputs`, `volume_cost` | 固定費、資材費、収量比例費の月別支出。保険料と減価償却は別に入力 |
| `living`, `debt`, `tax`, `capex` | 家計への純支出、元利返済、税金、設備・修繕支出 |
| `other`, `loans`, `prior_insurance` | その他の入金、新規借入、前期以前の保険金。最後の項目だけ初年度限定 |
| `events` | 特定年月の臨時収支。例は `[{"year":2,"month":4,"amount":-80}]` で2年目の第4月に80万円の支出 |
| `cash`, `reserve`, `long_term` | A・B・Cの期首残高 |
| `floor`, `cash_target`, `reserve_target` | 最低現金残高、AとBの補充目標 |
| `processing`, `insurance` | 加工条件と保険条件。加工なしは `gamma` を0、無保険は `rate` と `annual_premium` をともに0に設定 |
| `stresses` | 特定年の収量・価格・資材費・資産の倍率、修繕費、保険金の追加遅延月数 |

出力先には、条件別の集計表 `summary.csv`、年別の指標 `annual.csv`、月別の残高分布 `monthly.csv`、実際に使用した設定 `settings.json` が保存されます。CSVの確率・収益率は0.01が1％です。「例1」は最初の試行の推移で、全体の平均ではありません。

---

## 4. シミュレーション結果と経営判断への活用

### 4.1 どの条件で資金が不足するか

同じ乱数を使い、基準条件と5つのストレス条件を個別に試算しました。必要期首現金は、すべてを現金で保有すると仮定し、5年間の資金不足確率を1％以内に収めるための試算上の最小額です。

| 条件 | 5年間の累積不足確率 | 必要期首現金（万円） | 初年SAR | RFC |
|---|---:|---:|---:|---:|
| 基準 | 11.51％ | 677.6 | 3.06 | 0.741 |
| 1〜3年目の収量が各年35％減 | 98.54％ | 960.0 | 0.80 | 0.530 |
| 初年の単価が30％下落 | 89.57％ | 928.0 | 0.84 | 0.548 |
| 初年の資材費が50％増 | 100.00％ | 880.5 | 1.13 | 0.582 |
| 保険金の入金がさらに3か月遅延 | 11.51％ | 677.8 | 3.06 | 0.740 |
| 複合ショック | 100.00％ | 1,482.3 | 0.53 | 0.354 |

複合ショックは、最初の2年間に収量を0.7倍、資材費を1.5倍、運用資産の年間元利合計倍率を0.8倍とし、両年の4月に80万円の修繕費を加えます。保険金は全期間でさらに3か月遅らせます。

表の累積不足確率はA・Bを実際の換金ルールで動かした結果です。必要期首現金は運用も換金待ちもない別の比較条件です。677.6万円とAの差額を、そのまま借入必要額として扱うことはできません。

### 4.2 営業利益が残っても、春に現金が足りない理由

初年度の資材費が50％増えると、SARは1.13である一方、1万通りのすべてで最低現金残高を割りました。支払いが集中する最初の5か月を、平常の資材費で確認してみます。

| 1〜5月の支出 | 合計（万円） |
|---|---:|
| 固定費 | 120 |
| 資材費 | 240 |
| 家計への支出 | 60 |
| 元利返済 | 25 |
| 納税 | 20 |
| 保険料 | 15 |
| 合計 | 480 |

この間に売上の入金はありません。AとBの合計560万円から480万円を支払うと、運用損益・換金費用を無視した残りは80万円です。最低残高50万円に対する余裕は**30万円**しかありません。資材費が50％増えると追加支出は120万円です。秋の採算を改善する施策と並べて、資材の支払時期や初夏までの現金の確保を検討する理由がここにあります。

基準条件でも、初年5月に初めて最低残高を割った試行が295件あります。初年度の保険金が入るのは最速でも翌年6月なので、この295件を防ぐためには別の手段が必要です。

### 4.3 金融資産の総額を変えずに、配分を変える

Bを260万円に固定し、期首のCからAに50万円ずつ振り向けて試算します。総額はどのケースでも660万円です。Aの補充目標は300万円のままです。

| 期首A | 期首B | 期首C | 初年5月の初回不足件数 | 5年間の累積不足確率 | RFC |
|---:|---:|---:|---:|---:|---:|
| 300 | 260 | 100 | 295 | 11.51％ | 0.741 |
| 350 | 260 | 50 | 0 | 3.95％ | 0.808 |
| 400 | 260 | 0 | 0 | 1.55％ | 0.875 |

この農園では、期首の現金を50万円増やすと、初年5月の不足は今回の試行で観測されなくなりました。一方、100万円増やしても、5年間の累積不足確率は目標例の1％を上回ります。季節的な支払いへの対策と、複数年の備えを分けて考えることができます。

以下を本体と同じフォルダに `compare_cash.py` として保存し、`python3 compare_cash.py` で再現できます。Colabでは本体を書き出した後、別セルでそのまま実行できます。

```python
from farm_financial_resilience import DEFAULT, run

for shift in (0, 50, 100):
    config = dict(DEFAULT, cash=300 + shift, long_term=100 - shift)
    summary, annual, monthly = run(config)
    print(
        f"A={config['cash']} B={config['reserve']} C={config['long_term']}",
        f"5月の初回不足={monthly[4]['初回不足件数']}件",
        f"累積不足確率={summary['累積不足確率']:.2%}",
        f"RFC={summary['RFC']:.3f}",
    )
```

### 4.4 本業と運用資産が同時に悪化する場合

基準条件の初年に、本業売上が下位10％だった1,000通りを取り出すと、Bの平均収益率は約＋0.34％です。一方、その中でBの運用成績が悪い方から50通りの平均は約−4.78％でした。Cではそれぞれ約−0.81％と約−31.34％です。

危機対応資金を選ぶ際には、平均収益率に加えて、悪い条件でいくら換金できるか、いつ入金されるかを確認します。ここではCを決済に使わないため、Cの値下がりは直接には資金不足を引き起こしません。

---

## 5. 実装・運用におけるリスクと対策

* **確率の解釈**　1万通りのすべてで不足しても、現実の発生確率が100％と確定するわけではありません。各ストレス条件は、指定したショックが生じた場合の試算です。基準条件の標準誤差は約0.32パーセントポイントで、分布や相関の見積もりの誤差は含みません。
* **月内の支払順序**　月末残高では、月初に支払い、月末に入金されるケースの一時的な不足を見落とします。余裕の少ない月は支払日ごとの予定表で確認します。Bの売却は目標額割れに反応する方式で、将来の支払いを先読みしません。
* **保険の近似**　実際の基準収入の更新、補償下限、積立方式、対象となる加工品、共済の個別条件は自動判定しません。契約と[農林水産省の収入保険の解説](https://www.maff.go.jp/j/keiei/nogyohoken/syunyuhoken/syousai.html)を確認してください。
* **収量・価格と物価の設定**　年ごとの収量や単価を各月に配分するため、収穫時期のずれや月内の暴落を直接表現できません。売上、事業費、家計支出などは物価調整しますが、税額、借入返済、設備支出などは入力した名目額のままです。臨時の支払いは `events` で補えます。
* **運用資産の評価**　年間の運用倍率を月々に均等配分しています。実際の売却制限や急落を調べる場合は、換金までの期間や運用倍率を変えて比較します。配分比較は期首の保有額を置き換えた試算で、保有中の資産を売却する際の税や費用は含みません。
* **経営継続の判断**　現金がマイナスになっても、その後の不足額を追うため計算を続けます。追加融資や撤退は自動実行しません。RFCが1を下回った場合は、資金不足の時期と規模を確認し、支払条件の変更、経営改善、縮小、撤退に必要な金額を比較します。

自園で最初に確認したいのは、**最低残高を割る試行が最も集中する月と、その直前の支出**です。そこから条件を一つずつ変えれば、本業の採算改善、保険の見直し、手元現金の積み増しのうち、どの対策がいつ効くかを比較できます。
