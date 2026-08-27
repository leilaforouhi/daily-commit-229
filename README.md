def rotate_left(items, positions):
    if not items:
        return []

    positions %= len(items)

    return items[positions:] + items[:positions]


if __name__ == "__main__":
    values = ["A", "B", "C", "D", "E"]
    positions = 2

    print(f"Original: {values}")
    print(f"Rotated left: {rotate_left(values, positions)}")
