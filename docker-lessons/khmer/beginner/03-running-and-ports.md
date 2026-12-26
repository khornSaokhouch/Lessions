# កម្រិតដំបូង ០៣: ការដំណើរការ Container និង Port Mapping

## ពន្យល់ឱ្យងាយយល់
តាមលំនាំដើម Container គឺដូចជាបន្ទប់បិទជិតមួយ៖ Web server ដែលរត់នៅខាងក្នុងលើ port `80` មិនអាចចូលមើលពី Browser លើកុំព្យូទ័ររបស់អ្នកបានទេ លុះត្រាតែអ្នកបើក "បង្អួច" ភ្ជាប់មកខាងក្រៅ។

**Port mapping** (`-p HOST_PORT:CONTAINER_PORT`) ភ្ជាប់ port លើកុំព្យូទ័ររបស់អ្នក (Host) ទៅកាន់ port នៅខាងក្នុង Container។ ឧទាហរណ៍ `-p 8080:80` មានន័យថា៖ *"ពេលខ្ញុំបើក `http://localhost:8080` លើកុំព្យូទ័រ សូមបញ្ជូនវាទៅ port `80` ក្នុង container។"*

## ឧទាហរណ៍ជាជំហានៗ

### ឧទាហរណ៍ទី ១: រត់ Web Server ជាមួយ Port Mapping
```bash
# -d = រត់នៅផ្ទៃខាងក្រោយ
# -p 8080:80 = ភ្ជាប់ port 8080 (កុំព្យូទ័រ) -> port 80 (container)
# --name web = ដាក់ឈ្មោះ container ថា 'web'
docker run -d -p 8080:80 --name web nginx:alpine

# សាកល្បងពី terminal (ឬបើក http://localhost:8080 ក្នុង browser)
curl http://localhost:8080
```

### ឧទាហរណ៍ទី ២: មើល Logs របស់ Container
ពេល container រត់នៅផ្ទៃខាងក្រោយ (`-d`) អ្នកមិនឃើញលទ្ធផលក្នុង terminal ទេ។ ប្រើ `docker logs` ដើម្បីមើល។

```bash
# បង្ហាញ logs ទាំងអស់របស់ container 'web'
docker logs web

# តាមដាន logs ផ្ទាល់ភ្លាមៗ (-f = follow), ចុច Ctrl+C ដើម្បីឈប់
docker logs -f web
```

### ឧទាហរណ៍ទី ៣: ចូលទៅខាងក្នុង Container (`docker exec`)
ពេលខ្លះអ្នកត្រូវការបើក shell នៅខាងក្នុង container ដែលកំពុងរត់ដើម្បីពិនិត្យឯកសារ ឬជួសជុលកំហុស។

```bash
# បើក shell (sh) នៅខាងក្នុង container 'web'
docker exec -it web sh

# នៅខាងក្នុង container ពិនិត្យឯកសារ HTML របស់ Nginx៖
# ls /usr/share/nginx/html
# cat /usr/share/nginx/html/index.html
# exit
```

## តារាងសង្ខេបពាក្យបញ្ជា និង Flags

| Flag / ពាក្យបញ្ជា | អត្ថន័យ |
| :--- | :--- |
| `-p 8080:80` | ភ្ជាប់ host port `8080` ទៅ container port `80` |
| `-d` | Detached mode (រត់នៅផ្ទៃខាងក្រោយ) |
| `--rm` | លុប container ស្វ័យប្រវត្តិពេលវាឈប់ |
| `docker logs <name>` | មើល logs របស់ container |
| `docker logs -f <name>` | មើល logs ផ្ទាល់ជាបន្តបន្ទាប់ |
| `docker exec -it <name> sh` | បើក shell អន្តរកម្មក្នុង container ដែលកំពុងរត់ |

## កំហុសទូទៅ និងគន្លឹះ

> **Tip:** ចងចាំលំដាប់របស់ `-p` គឺ **ខាងក្រៅ : ខាងក្នុង** (`-p HOST:CONTAINER`)។ បើដាក់បញ្ច្រាស Browser នឹងមិនអាចភ្ជាប់បានទេ!

> **Tip:** បើឃើញកំហុស `port is already allocated` មានន័យថាកម្មវិធីផ្សេងកំពុងប្រើ port `8080` លើម៉ាស៊ីនអ្នកហើយ។ សូមប្តូរទៅ port ផ្សេងដូចជា `-p 8081:80`។

## លំហាត់អនុវត្ត
1. រត់ Nginx container លើ port `9090`៖
   `docker run -d -p 9090:80 --name test-nginx nginx:alpine`
2. បើក `http://localhost:9090` ក្នុង browser (ឬរត់ `curl http://localhost:9090`)។
3. រត់ `docker logs test-nginx` ដើម្បីមើលសំណើ HTTP `GET /`។
4. ប្រើ `docker exec -it test-nginx sh` ចូលខាងក្នុង រួចរត់ `echo "<h1>Updated!</h1>" > /usr/share/nginx/html/index.html` ហើយ `exit`។
5. Refresh `http://localhost:9090` ដើម្បីមើលការផ្លាស់ប្តូរ រួចលុបចោលដោយ `docker rm -f test-nginx`។
