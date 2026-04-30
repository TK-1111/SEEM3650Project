#Merge data
import urllib.request
import json
import pandas as pd
from functools import reduce


datasets = {
    'fps_hkd_val': {
        'url': 'https://api.hkma.gov.hk/public/market-data-and-statistics/monthly-statistical-bulletin/banking/ch-statistics-turnover-fps-hkd-payment-val',
        'keep_cols': ['end_of_month', 'rt_payment']
    },
    'fps_hkd_vol': {
        'url': 'https://api.hkma.gov.hk/public/market-data-and-statistics/monthly-statistical-bulletin/banking/ch-statistics-turnover-fps-hkd-payment-vol',
        'keep_cols': ['end_of_month', 'rt_payment']
    },
    'fps_reg': {
        'url': 'https://api.hkma.gov.hk/public/market-data-and-statistics/monthly-statistical-bulletin/banking/ch-statistics-fps-reg',
        'keep_cols': ['end_of_month', 'total_grand_total']
    },
    'comp_mon_sup': {
        'url': 'https://api.hkma.gov.hk/public/market-data-and-statistics/monthly-statistical-bulletin/money/supply-components-hkd',
        'keep_cols': ['end_of_month', 'demand_deposits_with_lb', 'm1_supply']
    },
    'hibor': {
        'url': 'https://api.hkma.gov.hk/public/market-data-and-statistics/monthly-statistical-bulletin/er-ir/hk-interbank-ir-periodaverage?segment=hibor.fixing',
        'keep_cols': ['end_of_month', 'ir_1m']
    },
    'clear_house_turnover': {
        'url': 'https://api.hkma.gov.hk/public/market-data-and-statistics/monthly-statistical-bulletin/banking/ch-statistics-ch-turnover',
        'keep_cols': ['end_of_month', 'chats_hkd']
    },
}

start_month = '2018-09'
end_month   = '2026-02'

dfs = []

for name, cfg in datasets.items():
    url = cfg['url']
    keep_cols = cfg['keep_cols']

    with urllib.request.urlopen(url) as req:
        data = json.loads(req.read().decode('utf-8'))

    records = data['result']['records']
    df = pd.DataFrame(records)


    for col in keep_cols:
        if col not in df.columns:
            raise ValueError(f"dataset {name} missing column: {col}")


    df = df[keep_cols]


    df['end_of_month'] = pd.to_datetime(df['end_of_month'], errors='coerce')


    print(f"=== {name} ===")
    print("head():")
    print(df.head())
    print("end_of_month min:", df['end_of_month'].min(), "max:", df['end_of_month'].max())


    df = df.dropna(subset=['end_of_month'])


    mask = (df['end_of_month'] >= start_date) & (df['end_of_month'] <= end_date)
    df = df[mask]

    print(f"{name} rows in range {start_month}~{end_month}: {len(df)}")
    print("----------------------------------------")


    if not df.empty:
        dfs.append(df)

print("len(dfs) =", len(dfs))
if not dfs:
    raise ValueError("not available data in the specified date range")

merged = reduce(
    lambda left, right: pd.merge(left, right, on='end_of_month', how='outer'),
    dfs
)

merged = merged.sort_values('end_of_month').reset_index(drop=True)
merged['end_of_month'] = merged['end_of_month'].dt.strftime('%Y-%m')

output_file = 'merged.xlsx'
merged.to_excel(output_file, index=False)

print(f"output saved to: {output_file}")
