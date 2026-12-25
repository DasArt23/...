# ...

#include <cassert>
#include <cmath>
#include <iomanip>
#include <iostream>
#include <map>
#include <memory>
#include <optional>
#include <stdexcept>
#include <string>
#include <utility>
#include <vector>

class Instrument {
    std::string address_;
protected:
    virtual void printDetails(std::ostream& out) const = 0;
public:
    explicit Instrument(std::string address) : address_(std::move(address)) {}
    virtual ~Instrument() = default;

    const std::string& address() const { return address_; }
    void setAddress(std::string address) { address_ = std::move(address); }

    virtual double deviationPercent() const = 0;
    virtual bool alarm() const = 0;
    const char* status() const { return alarm() ? "тревога" : "норма"; }

    void print(std::ostream& out) const {
        out << address() << " | ";
        printDetails(out);
        out << " | отклонение " << deviationPercent() << "% | " << status();
    }
};

class Binary : public Instrument {
    bool active_ = false;
protected:
    virtual const char* event() const = 0;
    void printDetails(std::ostream& out) const override {
        out << event() << " — " << (triggered() ? "сработал" : "не сработал");
    }
public:
    using Instrument::Instrument;
    void setTriggered(bool value) { active_ = value; }
    bool triggered() const { return active_; }
    double deviationPercent() const override { return triggered() ? 100.0 : 0.0; }
    bool alarm() const override { return triggered(); }
};

class FloodSensor final : public Binary {
    const char* event() const override { return "Почва, датчик затопления"; }
public:
    using Binary::Binary;
};

class FireSensor final : public Binary {
    const char* event() const override { return "Атмосфера, датчик пожара"; }
public:
    using Binary::Binary;
};

class Speed : public Instrument {
    double speed_ = 0;
    double limit_;
protected:
    virtual const char* parameter() const = 0;
    void printDetails(std::ostream& out) const override {
        out << parameter() << " " << speed_ << " м/с, предел " << limit_ << " м/с";
    }
public:
    Speed(std::string address, double limit)
        : Instrument(std::move(address)), limit_(limit) {
        if (limit <= 0) throw std::invalid_argument("Предел скорости должен быть положительным");
    }
    void setSpeed(double value) { speed_ = value; }
    double deviationPercent() const override { return 100.0 * speed_ / limit_; }
    bool alarm() const override { return speed_ > limit_; }
};

class WindSensor final : public Speed {
    const char* parameter() const override { return "Атмосфера, скорость ветра"; }
public:
    using Speed::Speed;
};

class Temperature : public Instrument {
    double current_ = 0;
    double mean_ = 0;
    double difference() const { return std::abs(current_ - mean_); }
protected:
    virtual double limit() const = 0;
    virtual const char* medium() const = 0;
    void printDetails(std::ostream& out) const override {
        out << medium() << ", температура " << current_ << " °C, средняя "
            << mean_ << " °C, допуск ±" << limit() << " °C";
    }
public:
    using Instrument::Instrument;
    void setTemperature(double value) { current_ = value; }
    void setMean(double value) { mean_ = value; }
    double deviationPercent() const override { return 100.0 * difference() / limit(); }
    bool alarm() const override { return difference() > limit(); }
};

class WaterTemperature final : public Temperature {
    double limit() const override { return 5; }
    const char* medium() const override { return "Вода"; }
public:
    using Temperature::Temperature;
};

class SoilTemperature final : public Temperature {
    double limit() const override { return 10; }
    const char* medium() const override { return "Почва"; }
public:
    using Temperature::Temperature;
};

class AirTemperature final : public Temperature {
    double limit() const override { return 15; }
    const char* medium() const override { return "Атмосфера"; }
public:
    using Temperature::Temperature;
};

class EcoMonitoring {
    std::vector<std::unique_ptr<Instrument>> devices_;
public:
    using List = std::vector<const Instrument*>;
    using Groups = std::map<std::string, List>;

    // Система владеет датчиком. Ссылка сохраняется при добавлении других датчиков.
    template<class T, class... Args>
    T& add(Args&&... args) {
        auto device = std::make_unique<T>(std::forward<Args>(args)...);
        T& result = *device;
        devices_.push_back(std::move(device));
        return result;
    }

    // Строим группы по актуальным адресам, учитывая вызовы setAddress.
    Groups byAddress() const {
        Groups groups;
        for (const auto& device : devices_)
            groups[device->address()].push_back(device.get());
        return groups;
    }

    List alarms() const {
        List result;
        for (const auto& device : devices_)
            if (device->alarm()) result.push_back(device.get());
        return result;
    }

    double averageDeviation() const {
        if (devices_.empty()) return 0;
        double sum = 0;
        for (const auto& device : devices_) sum += device->deviationPercent();
        return sum / devices_.size();
    }

    void setMeanTemperature(double value) {
        for (auto& device : devices_)
            if (auto* t = dynamic_cast<Temperature*>(device.get()))
                t->setMean(value);
    }

    std::optional<std::string> fireAddress() const {
        for (const auto& device : devices_) {
            auto* fire = dynamic_cast<const FireSensor*>(device.get());
            if (fire && fire->triggered()) return fire->address();
        }
        return std::nullopt;
    }

    void print(std::ostream& out) const {
        for (const auto& [address, group] : byAddress()) {
            out << "\nАдрес установки — " << address << '\n';
            for (const auto* device : group) {
                device->print(out);
                out << '\n';
            }
        }
    }
};

int main() {
    EcoMonitoring system;
    const std::string park = "ул. Парковая, 1", lake = "ул. Озёрная, 2";
    auto& flood = system.add<FloodSensor>(lake);
    auto& fire = system.add<FireSensor>(lake);
    auto& wind = system.add<WindSensor>(park, 20);
    auto& water = system.add<WaterTemperature>(lake);
    auto& soil = system.add<SoilTemperature>(park);
    auto& air = system.add<AirTemperature>(park);

    fire.setAddress(park);
    flood.setTriggered(true);
    assert(!system.fireAddress()); // Затопление не означает пожар.
    flood.setTriggered(false);
    fire.setTriggered(true);
    wind.setSpeed(20);
    assert(!wind.alarm());
    wind.setSpeed(25);
    system.setMeanTemperature(20);
    water.setTemperature(15);
    soil.setTemperature(8);
    air.setTemperature(26);
    assert(!water.alarm() && water.deviationPercent() == 100);
    assert(system.alarms().size() == 3);

    std::cout << std::fixed << std::setprecision(2);
    system.print(std::cout);
    std::cout << "\nСреднее отклонение — " << system.averageDeviation() << "%\n";
    std::cout << "\nДатчики в состоянии тревоги\n";
    for (const auto* device : system.alarms()) {
        device->print(std::cout);
        std::cout << '\n';
    }
    if (auto address = system.fireAddress())
        std::cout << "\nПожар по адресу " << *address << '\n';
    else
        std::cout << "\nПожаров нет\n";
}