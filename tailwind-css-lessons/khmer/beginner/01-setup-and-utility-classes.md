# កម្រិតដំបូង ០១: ការដំឡើង និង Utility Classes

## 1. តើ Tailwind CSS ជាអ្វី?
ជំនួសឱ្យការសរសេរឯកសារ `.css` ដាច់ដោយឡែក Tailwind ផ្តល់ **utility classes** ផ្ទាល់នៅក្នុង `className` (ដូចជា `p-4`, `bg-blue-600`, `text-white`)។

## 2. ប៊ូតុងដំបូងរបស់អ្នក
```html
<button class="bg-blue-600 text-white px-4 py-2 rounded-lg font-medium">
  ចុចទីនេះ
</button>
```
- `bg-blue-600`: ផ្ទៃខាងក្រោយពណ៌ខៀវ
- `text-white`: អក្សរពណ៌ស
- `px-4 py-2`: គម្លាតខាងក្នុងឆ្វេង/ស្តាំ `16px`, លើ/ក្រោម `8px`
- `rounded-lg`: កាច់ជ្រុងមូល

## លំហាត់អនុវត្ត
បង្កើតប៊ូតុង "លុប (Delete)" ពណ៌ក្រហម ដែលមានជ្រុងមូល និងអក្សរពណ៌សដិត។
