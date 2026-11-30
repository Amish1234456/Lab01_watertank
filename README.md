# Lab01_watertank
Programming fundamentals 
#include <iostream>
using namespace std;

int main() {
    int level;

    cout << "Enter water level (0-100): ";
    cin >> level;

    while (level < 0 || level > 100) {
        cout << "Invalid reading! Enter again: ";
        cin >> level;
    }

    while (level < 100) {
        cout << "Water level: " << level << endl;
        cout << "Enter next water level: ";
        cin >> level;

        while (level < 0 || level > 100) {
            cout << "Invalid reading! Enter again: ";
            cin >> level;
        }
    }

    cout << "Water level: 100" << endl;
    cout << "Tank is full" << endl;

    return 0;
}
