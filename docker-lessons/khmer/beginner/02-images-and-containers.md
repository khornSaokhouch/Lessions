# កម្រិតដំបូង ០២: Images និង Containers

## ពន្យល់ឱ្យងាយយល់
អ្នកចាប់ផ្តើមដំបូងតែងច្រឡំរវាង **Image** និង **Container** ប៉ុន្តែភាពខុសគ្នារបស់វាសាមញ្ញណាស់៖
- **Image** គឺជា **គម្រូដើមដែលនៅនឹងថ្កល់** (ដូចជាឯកសារ `.zip` ឬ Class ក្នុងការសរសេរកូដ)។ អ្នកមិនអាច "រត់" គម្រូផ្ទាល់បានទេ គឺត្រូវបង្កើត container ចេញពីវា។
- **Container** គឺជា **កម្មវិធីដែលកំពុងដំណើរការ** បង្កើតចេញពី Image នោះ។ អ្នកអាចបង្កើត container ១, ៥ ឬ ១០០ ចេញពី Image តែមួយបាន។

## ឧទាហរណ៍ជាជំហានៗ

### ឧទាហរណ៍ទី ១: ទាញយក និងមើលបញ្ជី Images
អ្នកអាចទាញយក image ពី Docker Hub មកទុកក្នុងម៉ាស៊ីនមុនពេលដំណើរការ។

```bash
# ទាញយក image របស់ nginx web server
docker pull nginx:alpine

# បង្ហាញបញ្ជី images ទាំងអស់ក្នុងម៉ាស៊ីនរបស់អ្នក
docker images
```

### ឧទាហរណ៍ទី ២: បង្កើត ពិនិត្យ និងបញ្ឈប់ Containers
តោះសាកល្បងរត់ container នៅផ្ទៃខាងក្រោយ (background) ពិនិត្យស្ថានភាព រួចបញ្ឈប់វា។

```bash
# រត់ nginx នៅផ្ទៃខាងក្រោយ (-d) និងដាក់ឈ្មោះ (--name)
docker run -d --name my-web nginx:alpine

# មើល containers ដែលកំពុងដំណើរការ
docker ps

# មើល containers ទាំងអស់ (រួមទាំងអាដែលបានឈប់)
docker ps -a

# បញ្ឈប់ container
docker stop my-web

# ចាប់ផ្តើមដំណើរការវាម្តងទៀត
docker start my-web
```

### ឧទាហរណ៍ទី ៣: សម្អាត Containers និង Images ដែលឈប់ប្រើ
Containers ដែលបានឈប់ និង images ចាស់ៗស៊ីទំហំថាសរឹង។ វិធីសម្អាត៖

```bash
# បញ្ឈប់ និងលុប container (-f បង្ខំឱ្យលុបទោះកំពុងរត់)
docker rm -f my-web

# លុប image
docker rmi nginx:alpine

# លុប containers ដែលឈប់ទាំងអស់ក្នុងពេលតែមួយ
docker container prune -f
```

## តារាងសង្ខេបពាក្យបញ្ជា

| ពាក្យបញ្ជា | មុខងារ |
| :--- | :--- |
| `docker pull <image>` | ទាញយក image ពី Docker Hub |
| `docker images` | បង្ហាញ images ទាំងអស់ក្នុងម៉ាស៊ីន |
| `docker run -d --name <name> <image>` | បង្កើត និងរត់ container នៅផ្ទៃខាងក្រោយ |
| `docker ps` | បង្ហាញ containers ដែលកំពុងរត់ |
| `docker ps -a` | បង្ហាញ containers ទាំងអស់ (រត់ + ឈប់) |
| `docker stop <name>` | បញ្ឈប់ container |
| `docker rm <name>` | លុប container ដែលបានឈប់ |
| `docker rmi <image>` | លុប image ពីម៉ាស៊ីន |

## កំហុសទូទៅ និងគន្លឹះ

> **Tip:** អ្នកមិនអាចលុប image ដោយ `docker rmi` បានទេ ប្រសិនបើនៅមាន container (សូម្បីតែ container ដែលឈប់ហើយ) កំពុងប្រើ image នោះ។ ត្រូវលុប container ជាមុនសិនដោយ `docker rm` ទើបលុប image តាមក្រោយ។

> **Tip:** គួរតែដាក់ឈ្មោះឱ្យ container ដោយប្រើ `--name` (ឧទាហរណ៍ `--name api-server`)។ បើមិនដូច្នោះទេ Docker នឹងដាក់ឈ្មោះចៃដន្យឱ្យ ដែលពិបាកចងចាំ។

## លំហាត់អនុវត្ត
1. ទាញយក `busybox` image ដោយប្រើ `docker pull busybox`។
2. រត់ container ឈ្មោះ `my-box` ដែលបោះពុម្ពសាររួចបិទ៖ `docker run --name my-box busybox echo "Docker is fun!"`។
3. រត់ `docker ps` — សង្កេតឃើញថា `my-box` មិនបង្ហាញទេព្រោះវាចប់ការងារហើយ។
4. រត់ `docker ps -a` ដើម្បីឃើញ `my-box` មានស្ថានភាព `Exited (0)`។
5. សម្អាតដោយរត់ `docker rm my-box` និង `docker rmi busybox`។
