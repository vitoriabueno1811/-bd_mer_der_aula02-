cat << 'EOF' > conversor.py
import csv
import sys

input_file = sys.argv[1]
output_file = sys.argv[2]

with open(input_file, mode='r', encoding='utf-8') as f:
    reader = csv.reader(f)
    rows = list(reader)

if not rows:
    sys.exit()

headers = rows[0]
data = rows[1:]

with open(output_file, mode='w', encoding='utf-8') as out:
    out.write('| ' + ' | '.join(headers) + ' |\n')
    out.write('| ' + ' | '.join(['---'] * len(headers)) + ' |\n')
    for row in data:
        out.write('| ' + ' | '.join(row) + ' |\n')

print("Conversão concluída!")
EOF
