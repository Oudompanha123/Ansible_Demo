# គំរូ Ansible ជាភាសាខ្មែរ

គំរូនេះបង្កើតគេហទំព័រតូចមួយលើម៉ាស៊ីនរបស់អ្នក។ មិនត្រូវការ server ឬសិទ្ធិ sudo ដើម្បីដំណើរការ playbook ទេ។

## ឯកសារ

- `inventory.ini`៖ បញ្ជីម៉ាស៊ីន
- `site.yml`៖ playbook (ការងារដែលត្រូវធ្វើ)
- `index.html.j2`៖ template នៃទំព័រ

## របៀបដំណើរការ

ប្រើ Linux, macOS ឬ WSL លើ Windows។

1. ដំឡើង Ansible (ត្រូវមាន pipx ជាមុន)៖

       pipx install --include-deps ansible

2. ចូលទៅក្នុងថតនេះ រួចដំណើរការ playbook៖

       ansible-playbook -i inventory.ini site.yml

3. បើកគេហទំព័រ៖

       python3 -m http.server 8000 --bind 127.0.0.1 --directory website

   ចូលទៅ http://localhost:8000 ។ ចុច Ctrl+C ដើម្បីបញ្ឈប់។

## សាកល្បង

1. ដំណើរការ playbook ម្ដងទៀត៖ អ្នកនឹងឃើញ `changed=0` ព្រោះគ្មានអ្វីត្រូវកែ។
2. ប្ដូរ `site_title` ក្នុង `site.yml` រួចដំណើរការម្ដងទៀត៖ មានតែទំព័រ HTML ទេដែលផ្លាស់ប្ដូរ។
3. មើលការផ្លាស់ប្ដូរដោយមិនទាន់អនុវត្ត៖

       ansible-playbook -i inventory.ini site.yml --check --diff
