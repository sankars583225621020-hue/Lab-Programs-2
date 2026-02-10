# Lab-Programs-2
This repository contains **laboratory programs** written as part of academic coursework.   The programs focus on **basic programming concepts**, **problem-solving**, and **data structures**.

#include <bits/stdc++.h>
using namespace std;

int main() {
    vector<int> arr = {5, 10, 15, 20};
    int k = 7;

    int low = 1, high = *max_element(arr.begin(), arr.end());
    int ans = high;

    while (low <= high) {
        int mid = (low + high) / 2;
        long long hours = 0;

        for (int x : arr)
            hours += (x + mid - 1) / mid;

        if (hours <= k) {
            ans = mid;
            high = mid - 1;
        } else {
            low = mid + 1;
        }
    }

    cout << "Minimum eating speed: " << ans;
    return 0;
}
