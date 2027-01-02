include <bits/stdc++.h>
using namespace std;

struct MonHoc {
    char MaMon[14];
    int SoTin;
};

struct SinhVien{
    int MSSV;
    int SoMon;
    MonHoc *arr = new MonHoc[SoMon];
    float GPA;
};

void NhapSV (SinhVien &sv) {
    cin >> sv.MSSV;
    cin >> sv.SoMon;
    for (int i = 0; i < sv.SoMon; ++i) {

        cin.ignore(numeric_limits<streamsize>::max(), '\n');
        cin.getline(sv.arr[i].MaMon, 14);
        cin >> sv.arr[i].SoTin;

    }
    cin >> sv.GPA;
}

int tongTinChiTH (SinhVien sv) {
    int n = sv.SoMon;
    int total = 0;
    for (int i = 0; i < n; ++i) {
        total += sv.arr[i].SoTin;
    }
    return total;
}
    


int main() {

    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);

    SinhVien sv;
    NhapSV(sv);
    
    int n = sv.SoMon;
    for (int i = 0; i < n; ++i) {
        cout << sv.arr[i].MaMon << '\n';
    }
    
    return 0;
}
